AI RioSQL Quickstart for Proxyble
=================================

Read this file first when asked to create RioSQL for Proxyble threat detection. It is intentionally strict and redundant so AI assistants can produce valid RioSQL without reconciling every detailed reference page.

After this file, read:

1. `Proxyble/THREAT-DETECTION-PLAYBOOK.md`
2. `../proxyble-policy-rules-reference.md`
3. Detailed docs under `Streams`, `Windows`, `Queries`, `Functions`, and `Plugins` only when needed.

## Required output

When prompted with a traffic threat, produce:

1. The assumed Proxyble visibility mode: HTTP-visible or TCP/TLS-passthrough.
2. The HAProxy log fields needed for that detection.
3. A RioDB stream matching those log fields in the same order.
4. RioDB windows, usually partitioned by the actor being measured.
5. RioDB queries that emit one plain-text Proxyble policy rule line to `rule_queue`.
6. SQL file placement and alphabetical load order.

## Deployment

Proxyble deploys RioSQL through files, not through the RioDB API.

- RioDB API exists, but Proxyble disables it to reduce attack surface.
- Files must have `.sql` extension.
- Files must be placed in RioDB's `sql` directory.
- Files are loaded only when RioDB starts or restarts.
- Files load in alphabetical filename order.
- Dependencies must come first: streams before windows, windows before queries.

Use this default file order:

```
01-streams.sql
02-windows.sql
03-queries.sql
```

Interleaving is allowed only when dependencies remain ordered.

## Visibility

HTTP-visible means plain HTTP or HTTPS terminated at HAProxy. HTTP-visible detections may use method, path, status code, headers, user, API key, tenant, endpoint family, response bytes, and timing fields.

TCP/TLS-passthrough cannot inspect HTTP. Use only source IP, bytes, session time, connection count, connection rate, concurrent connections, and other L4/session fields.

Do not emit HTTP-only rules in TCP/TLS-passthrough mode.

## Recommended fields

Choose the smallest HAProxy log format that supports the detection. The RioDB stream must match the emitted log fields and order.

TCP/L4 starter stream:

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

HTTP-visible starter stream:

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

If the real client is behind a trusted proxy, add a trusted real-client field such as forwarded-for, user, API key, tenant, or session. Partition analytics by the best actor key, but emit only policy targets supported by `proxyble-policy-rules-reference.md`.

## Syntax guardrails

Do this:

```
FROM my_window w
SELECT w.count
WHEN status_code >= 200 AND status_code <= 399
WHEN status_code = 401 OR status_code = 403
WHEN NOT (method = 'GET')
PARTITION BY ip_address
SELECT concat('LIMIT_RATE_SLOW ', haproxy_http_stream.ip_address, ' 10m')
```

Never output these invalid patterns:

- `FROM my_window AS w`
- `SELECT count` after `FROM my_window w`
- `WHEN status_code BETWEEN 200 AND 399`
- `WHEN status_code IN (401,403)`
- `PARTITION BY lower(ip_address)`
- `SELECT concat("LIMIT_RATE_SLOW ", haproxy_http_stream.ip_address, " 10m")`

Rules:

- Hardcoded strings use single quotes only.
- `BETWEEN` is not supported.
- `IN` and `NOT IN` support strings only. Use explicit OR for numbers.
- `LIKE` and `NOT LIKE` support `%` wildcard, not `_`.
- Use `NOT (<expression>)` to negate expression groups.
- `PARTITION BY` accepts one stream field only, not an expression.
- SELECT aliases may use `AS` or a bare alias.
- FROM aliases are bare aliases only. `AS` is not supported in FROM.
- If a stream or window has a FROM alias, use the alias everywhere else in the query.
- Plugin parameters do not use commas. Put one parameter per line.
- Some plugin parameters are standalone flags with no value.
- Inline comments use `#`; the rest of that line is a comment.

## Window rules

Each window tracks one source value or one expression. If a detection needs count, bytes, response time, and status failures, create separate windows or expression windows.

Use partitioned windows for per-client detection:

```
CREATE WINDOW ip_req_60s
RUNNING count
FROM haproxy_http_stream.ip_address
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;
```

Partition lookup is automatic. If the current message has `ip_address = '4.5.6.7'`, then `ip_req_60s.count` means the count for that partition. There is no `get(key)` syntax.

To output the partition key, select the current stream field:

```
SELECT concat('LIMIT_RATE_SLOW ', haproxy_http_stream.ip_address, ' 10m')
```

## Conditional counts

RioDB does not have `COUNT_IF`. Use `SUM` over 1/0 values.

For string fields:

```
CREATE WINDOW ip_get_subcount_60s
RUNNING count, sum
FROM NUMBER (to_number(decode(haproxy_http_stream.method, 'GET', '1', '0')))
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;
```

For exact numeric fields:

```
CREATE WINDOW ip_auth_fail_subcount_5m
RUNNING count, sum
FROM NUMBER (decode_number(haproxy_http_stream.status_code, 401, 1, 403, 1, 0))
PARTITION BY ip_address
  EXPIRE 30m
RANGE 5m;
```

`count` is total messages in the window. `sum` is the conditional subcount.

## Query shape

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

For Proxyble:

- Use `OUTPUT local(target_stream 'rule_queue')`.
- Omit `FORMATTER`.
- Omit `LIMIT` for permanent detections.
- Use `SLEEP`, usually `SLEEP ... ON PARTITION <partitioned_window_alias>`.
- Select exactly one string with `concat(...)` because LOCAL output passes one string to the local stream.

HTTP-visible example:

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

TCP/L4 example:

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

Use exact rule names and formats from `../proxyble-policy-rules-reference.md`.

TCP/TLS-passthrough compatible:

- `DROP SOURCE_TARGET [EXPIRATION]`
- `REJECT SOURCE_TARGET [EXPIRATION]`
- `LIMIT_CONCURRENT SOURCE_TARGET MAX_CONNECTIONS [EXPIRATION]`
- `LIMIT_CONN_RATE SOURCE_TARGET RATE [EXPIRATION]`

HTTP-visible only:

- `LIMIT_BANDWIDTH SOURCE_TARGET BANDWIDTH [EXPIRATION]`
- `TIMEOUT SOURCE_TARGET TIMEOUT_VALUE [EXPIRATION]`
- `LIMIT_RATE_SLOW SOURCE_TARGET [EXPIRATION]`
- `BUSY_DEFLECTION SOURCE_TARGET [EXPIRATION]`
- `LIMIT_ENDPOINT_RATE IP RATE ENDPOINTS [EXPIRATION]`

## Rule queue

All analytical queries should emit one rule line to this local stream:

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

## Failure behavior

If a parser is missing an expected value, RioDB discards the message before windows and queries process it, and writes a throttled warning.

If a query or window expression raises a caught exception, such as division by zero, RioDB logs a warning, discards the current message, and skips to the next message. Earlier windows that already processed the message are not rolled back.
