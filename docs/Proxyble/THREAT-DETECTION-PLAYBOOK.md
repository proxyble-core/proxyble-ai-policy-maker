Proxyble Threat Detection Playbook
==================================

AI assistants should read `../AI-RIOSQL-QUICKSTART.md` before this file. The quickstart is the strict, copy-safe version of the rules in this longer playbook.

Use this page when creating RioSQL for a Proxyble traffic threat, such as API floods, credential pressure, endpoint discovery, scraping, retry storms, or connection hoarding.

RioDB is generic. It does not know Proxyble rule names. A query output such as `LIMIT_CONN_RATE` is just a hardcoded string to RioDB. The downstream proxyble-rules-agent expects exact rule names and formats documented in `proxyble-ai-policy-maker/proxyble-policy-rules-reference.md`.

## Workflow

1. Identify the threat and the visibility needed to detect it.
2. Decide which fields HAProxy should emit in its UDP access log.
3. Create a RioDB stream whose fields match the emitted log format.
4. Create one-field windows for each metric to aggregate.
5. Partition windows by the actor being measured, usually `ip_address`, trusted forwarded-for, user, API key, tenant, or session.
6. Create queries that compare recent windows against thresholds or baselines.
7. Emit exactly one plain-text Proxyble policy rule line to `rule_queue`.
8. Use `SLEEP`, usually `SLEEP ... ON PARTITION <window>`, to avoid flooding the rule inbox.

## Visibility

HTTP-visible mode means plain HTTP or HTTPS terminated at HAProxy. HTTP-visible detections can use method, path, status code, headers, user identifiers, endpoint families, response bytes, and HTTP timings.

TCP or TLS-passthrough mode cannot inspect HTTP method, path, headers, status codes, or endpoint groups. Use only L4/source signals such as source IP, bytes, session time, connection count, connection rate, and termination state.

If a requested threat requires HTTP fields but the deployment is TCP/TLS-passthrough, either state that full detection requires HTTP-visible logging or provide an L4 fallback with weaker confidence.

## Choosing HAProxy log fields

Choose the smallest log format that supports the detection. High-throughput environments should not send fields that no RioDB query uses.

Recommended TCP/L4 starter fields:

| RioDB field | Type | Purpose |
| --- | --- | --- |
| `ip_address` | string | Source target and partition key. |
| `bytes_uploaded` | number | Bytes from client toward proxy/backend when available. |
| `bytes_sent` | number | Bytes sent back to the client. |
| `session_time_ms` | number | Total session/request time. |
| `concurrent_conn` | number | Current connection occupancy for the source. |

Example TCP HAProxy log format already used by Proxyble:

```
log-format "%ci %U %B %Tt %[sc_conn_cur(0)]"
```

Matching RioDB stream:

```
CREATE STREAM haproxy_tcp_stream (
        ip_address string,
        bytes_uploaded number,
        bytes_sent number,
        session_time_ms number,
        concurrent_conn number
)
INPUT UDP(port 5244)
PARSER log(
        pattern '* * * * *
'
);
```

Recommended HTTP-visible starter fields:

| RioDB field | Type | Purpose |
| --- | --- | --- |
| `ip_address` | string | Source target and fallback partition key. |
| `status_code` | number | Error, auth failure, and response class detection. |
| `client_id` | string | User, API key, tenant, or other trusted actor identifier if safely logged. |
| `method` | string | HTTP verb, useful for read/write ratios and bad-method detection. |
| `path` | string | Endpoint and route-family detection. |
| `bytes_uploaded` | number | Request/upload pressure. |
| `bytes_sent` | number | Download/scraping/data exfiltration pressure. |
| `response_time_ms` | number | Backend or response latency pressure. |

Example HTTP-visible stream. Adjust the HAProxy `log-format` and parser pattern to match the exact selected fields and order:

```
CREATE STREAM haproxy_http_stream (
        ip_address string,
        status_code number,
        client_id string,
        method string,
        path string,
        bytes_uploaded number,
        bytes_sent number,
        response_time_ms number
)
INPUT UDP(port 5244)
PARSER log(
        pattern '* * * * * * * *
'
);
```

If HAProxy sits behind a trusted proxy such as Cloudflare, the source IP may be the proxy's IP for many clients. In that case, log a trusted real-client field and partition analytics by that field. Only emit policy rules that the rule-agent can enforce; if the rule needs a source target, select the best supported source IP target.

## RioSQL syntax guardrails

Use these rules when translating threat formulas into RioSQL:

1. Hardcoded strings use single quotes only.
2. `PARTITION BY` accepts only one stream field, not an expression. Use `PARTITION BY ip_address`, not `PARTITION BY lower(ip_address)`. If expression partitioning becomes important, RioDB needs an enhancement.
3. Fields can be referenced with or without a stream prefix. Use the prefix when multiple sources have the same field name or when RioDB needs help identifying which stream feeds an expression.
4. SELECT aliases may use `AS` or a bare alias. FROM aliases are bare aliases only; `AS` is not supported in FROM.
5. If a stream or window has a FROM alias, that alias becomes mandatory everywhere else in the query.
6. `BETWEEN` is not supported. Write `status_code >= 200 AND status_code <= 399`.
7. `IN` and `NOT IN` currently support strings only. For numeric values, write explicit OR comparisons such as `status_code = 401 OR status_code = 403`. If numeric `IN` becomes important, RioDB needs an enhancement.
8. Plugin parameters do not need commas. Use one parameter per line, indented. Some plugin parameters are standalone flags with no value.
9. Inline comments with `#` are valid, but the rest of that line is a comment.
10. If the parser is missing an expected value, RioDB discards the message before windows and queries process it, and writes a throttled warning to the log.
11. Query and window expressions can raise caught exceptions such as division by zero. RioDB logs a warning, discards the current message, and skips to the next message. If earlier windows already processed that message, RioDB does not roll those updates back.
12. Proxyble deploys RioSQL by writing `.sql` files to RioDB's `sql` directory and restarting RioDB. The RioDB API exists, but Proxyble keeps it disabled to reduce attack surface.
13. RioDB loads `.sql` files only from the `sql` directory, only on startup, and in alphabetical filename order. Create dependencies first: streams before windows, windows before queries.

Recommended generated file order:

```
01-streams.sql
02-windows.sql
03-queries.sql
```

Interleaving is also valid when dependencies remain ordered, such as stream A, windows for stream A, queries for stream A, then stream B and its dependent objects.

## Window patterns

Each RioDB window tracks one value. If a detection needs request count, response time, bytes sent, distinct paths, and error count, create separate windows or expression windows for those values.

Use partitioned windows for per-client detections:

```
CREATE WINDOW ip_req_60s
RUNNING count
FROM haproxy_http_stream.ip_address
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;
```

Partition lookup is automatic. If the current message has `ip_address = '4.5.6.7'`, then `ip_req_60s.count` means the count for the `4.5.6.7` partition. There is no `get(key)` syntax.

To output the partition key, select the stream field:

```
SELECT concat('LIMIT_RATE_SLOW ', haproxy_http_stream.ip_address, ' 10m')
```

## Conditional counts

RioDB does not have `COUNT_IF`. `COUNT` counts all values entering a window.

Use this efficient pattern when you need a total count and a subcount in the same window:

```
CREATE WINDOW ip_get_subcount_60s
RUNNING count, sum
FROM NUMBER (to_number(decode(haproxy_http_stream.method, 'GET', '1', '0')))
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;
```

`ip_get_subcount_60s.count` is all requests for the current IP partition. `ip_get_subcount_60s.sum` is GET requests for that partition.

For exact numeric fields, `decode_number` can avoid the string conversion:

```
CREATE WINDOW ip_auth_fail_subcount_5m
RUNNING count, sum
FROM NUMBER (decode_number(haproxy_http_stream.status_code, 401, 1, 403, 1, 0))
PARTITION BY ip_address
  EXPIRE 30m
RANGE 5m;
```

A separate conditional window is also valid and sometimes clearer:

```
CREATE WINDOW ip_404_60s
RUNNING count
FROM haproxy_http_stream.status_code
WHEN status_code = 404
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;
```

## Query pattern

Use this clause order:

```
SELECT ...
FROM ...
WHEN ...
OUTPUT ...
FORMATTER ...
LIMIT ...
SLEEP ...;
```

For Proxyble, omit `FORMATTER` and `LIMIT` in normal permanent detections. Always use single quotes for hardcoded strings.

HTTP-visible API flood example:

```
CREATE WINDOW ip_req_60s
RUNNING count
FROM haproxy_http_stream.ip_address
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;

CREATE WINDOW ip_req_30m
RUNNING count
FROM haproxy_http_stream.ip_address
PARTITION BY ip_address
  EXPIRE 2h
RANGE 30m;

SELECT  concat('LIMIT_RATE_SLOW ', haproxy_http_stream.ip_address, ' 10m')
FROM    haproxy_http_stream,
        ip_req_60s recent,
        ip_req_30m baseline
WHEN    baseline.is_full
AND     recent.count >= 120
AND     recent.count > ((baseline.count / 30) * 8)
OUTPUT  local(
        target_stream 'rule_queue'
)
SLEEP   10m ON PARTITION recent;
```

TCP/L4 connection pressure example:

```
CREATE WINDOW ip_conn_10s
RUNNING count
FROM haproxy_tcp_stream.ip_address
PARTITION BY ip_address
  EXPIRE 30m
RANGE 10s;

SELECT  concat('LIMIT_CONN_RATE ', haproxy_tcp_stream.ip_address, ' 25/second 10m')
FROM    haproxy_tcp_stream,
        ip_conn_10s c
WHEN    c.count >= 250
OUTPUT  local(
        target_stream 'rule_queue'
)
SLEEP   10m ON PARTITION c;
```

## Policy rule selection

Use only rule names and formats from `proxyble-policy-rules-reference.md`.

TCP/TLS-passthrough compatible rules:

- `DROP SOURCE_TARGET [EXPIRATION]`
- `REJECT SOURCE_TARGET [EXPIRATION]`
- `LIMIT_CONCURRENT SOURCE_TARGET MAX_CONNECTIONS [EXPIRATION]`
- `LIMIT_CONN_RATE SOURCE_TARGET RATE [EXPIRATION]`

HTTP-visible rules:

- All TCP/L4-compatible rules above.
- `LIMIT_BANDWIDTH SOURCE_TARGET BANDWIDTH [EXPIRATION]`
- `TIMEOUT SOURCE_TARGET TIMEOUT_VALUE [EXPIRATION]`
- `LIMIT_RATE_SLOW SOURCE_TARGET [EXPIRATION]`
- `BUSY_DEFLECTION SOURCE_TARGET [EXPIRATION]`
- `LIMIT_ENDPOINT_RATE IP RATE ENDPOINTS [EXPIRATION]`

When the detection is based on user, API key, tenant, or session, remember that those identity values are analytics keys, not automatically valid enforcement targets. Unless a future rule type supports identity targets, emit a supported source target, endpoint-scoped source IP rule, or global pressure rule.

## Rule queue

All analytical queries should send one string rule line to the local stream:

```
OUTPUT local(
        target_stream 'rule_queue'
)
```

RioDB currently cannot pass serialized multi-column output to a local stream. For Proxyble, always select one `concat(...)` value because `rule_queue` has one `line string` field.

One local stream and one file-output query should publish those lines to the rule-agent inbox:

```
CREATE STREAM rule_queue (
        line string
)
INPUT local;

SELECT  line
FROM    rule_queue
OUTPUT  file(
        directory '/var/spool/proxyble/rules'
        file_name 'inbox.tmp'
        cooldown_ms 3000
);
```
