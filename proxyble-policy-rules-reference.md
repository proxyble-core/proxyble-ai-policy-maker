# Proxyble Policy Rules Reference

This document describes security rules that can be applied by Proxyble. 


## Enforcement Backends

Proxyble routes each rule to exactly one backend.

NFTables handles aggressive network-level controls before traffic reaches HAProxy.

HAProxy handles application/proxy-layer controls using runtime maps.

## Protocol Modes

Proxyble rules must be interpreted through the deployment's traffic visibility:

| Mode | Meaning |
|---|---|
| HTTPS terminated at HAProxy | HAProxy decrypts TLS and can inspect HTTP method, path, headers, status, timing, and response metadata. |
| Plain HTTP | HAProxy can inspect HTTP directly without TLS termination. |
| TCP or TLS passthrough | HAProxy and proxyble-rule-agent can enforce only L4/source controls. HTTP headers, paths, status codes, API keys, tokens, and endpoint groups are not visible. |

For rule selection, "HTTP-visible" means either plain HTTP or HTTPS terminated at
HAProxy. Public production deployments should normally be HTTPS terminated at
HAProxy, optionally re-encrypted to upstream services.

## Rule Support Matrix

| Rule | Backend | HTTP-visible support | TCP/TLS-passthrough support | Notes |
|---|---|---|---|---|
| `DROP` | NFTables | Yes | Yes | L4 source-target control. |
| `REJECT` | NFTables | Yes | Yes | L4 source-target control. |
| `LIMIT_CONCURRENT` | NFTables | Yes | Yes | L4 connection occupancy control. |
| `LIMIT_CONN_RATE` | NFTables | Yes | Yes | L4 new-connection rate control. |
| `LIMIT_BANDWIDTH` | HAProxy | Yes | No | Requires HTTP-visible response handling in the current MVP. |
| `TIMEOUT` | HAProxy | Yes | No | Current MVP behavior is backend HTTP response timeout tightening. |
| `LIMIT_RATE_SLOW` | HAProxy | Yes | No | Returns HTTP `429`; not valid for opaque TCP. |
| `BUSY_DEFLECTION` | HAProxy | Yes | No | Returns HTTP `503`; not valid for opaque TCP. |
| `LIMIT_ENDPOINT_RATE` | HAProxy | Yes | No | Requires HTTP path prefix visibility and returns HTTP `429`. |

## Rule Types

Unless otherwise stated, rule formats use `SOURCE_TARGET` for the source to
control. `SOURCE_TARGET` may be an individual IP address or CIDR block.

Examples:

```text
192.0.2.10
198.51.100.0/24
```

`LIMIT_ENDPOINT_RATE` is the current exception: it accepts an individual source
IP only, not CIDR notation.

For `LIMIT_CONCURRENT` and `LIMIT_CONN_RATE`, a CIDR target is the enforcement
scope, not the counter key. NFTables tracks each matching source IP separately,
so one client inside a CIDR cannot consume the connection limit or rate bucket
for the rest of the CIDR.

Global controls are for global rate-limiting or pressure parameters. They should
not be used as global hard-denial actions such as `REJECT 0.0.0.0/0` or
`DROP 0.0.0.0/0`.

Identity-aware analytics are supported upstream in RioDB through HAProxy log
fields, but identity literals are not valid enforcement targets in this rule
reference. If abuse is detected by user, API key, token, tenant, session, or
agent identifier, RioDB should emit supported rules against the observed source
target, endpoint-scoped source IP, or global rate/pressure parameter unless a
future rule type explicitly defines identity-targeted enforcement.

### DROP

Format:

```text
DROP SOURCE_TARGET [EXPIRATION]
```

Backend: NFTables

Protocol support: HTTP-visible and TCP/TLS-passthrough.

Effect: silently drops packets from the source target.

Technical behavior: Proxyble creates a per-rule NFTables source scope set and drops traffic matching that source. Separate scope sets allow overlapping IP and CIDR rules to coexist cleanly.

Use when: the source is clearly hostile and should be blocked with minimum processing overhead.

Example:

```text
DROP 192.0.2.10 1h
DROP 198.51.100.0/24 30m
```

### REJECT

Format:

```text
REJECT SOURCE_TARGET [EXPIRATION]
```

Backend: NFTables

Protocol support: HTTP-visible and TCP/TLS-passthrough.

Effect: rejects traffic from the source target instead of silently dropping it.

Technical behavior: Proxyble creates a per-rule NFTables source scope set and rejects traffic matching that source. Separate scope sets allow overlapping IP and CIDR rules to coexist cleanly.

Use when: you want the client to receive an immediate rejection instead of timing out.

Example:

```text
REJECT 192.0.2.11 10m
REJECT 203.0.113.0/24 10m
```

### LIMIT_CONCURRENT

Format:

```text
LIMIT_CONCURRENT SOURCE_TARGET MAX_CONNECTIONS [EXPIRATION]
```

Backend: NFTables

Protocol support: HTTP-visible and TCP/TLS-passthrough.

Effect: limits how many concurrent active connections each matching source IP may hold.

Technical behavior: NFTables uses the source target as a scope set, then uses a dynamic per-source set keyed by `ip saddr`. Connection tracking drops traffic when that individual source IP exceeds the configured active connection count.

Use when: a client is opening too many simultaneous connections, such as connection hoarding, pool abuse, or low-rate resource exhaustion. CIDR targets are useful when the same cap should apply to many possible client IPs without making them share one collective connection pool.

Example:

```text
LIMIT_CONCURRENT 192.0.2.12 50 30m
LIMIT_CONCURRENT 198.51.100.0/24 200 30m
```

### LIMIT_CONN_RATE

Format:

```text
LIMIT_CONN_RATE SOURCE_TARGET RATE [EXPIRATION]
```

Backend: NFTables

Protocol support: HTTP-visible and TCP/TLS-passthrough.

Effect: limits how quickly each matching source IP may create new connections.

Technical behavior: NFTables uses the source target as a scope set, then uses a dynamic per-source set keyed by `ip saddr`. New connections are dropped when that individual source IP exceeds the configured connection rate.

Rate format:

```text
25/second
100/minute
```

Use when: a client is creating bursts of new connections, such as connection floods, scanner behavior, or aggressive retry loops. CIDR targets are useful when the same rate should apply to many possible client IPs without making them share one collective rate bucket.

Example:

```text
LIMIT_CONN_RATE 192.0.2.13 25/second 10m
LIMIT_CONN_RATE 203.0.113.0/24 100/minute 10m
```

### LIMIT_BANDWIDTH

Format:

```text
LIMIT_BANDWIDTH SOURCE_TARGET BANDWIDTH [EXPIRATION]
```

Backend: HAProxy

Protocol support: HTTP-visible only.

Effect: limits response bandwidth for the source target.

Technical behavior: HAProxy maps the source target to `BW_LIM` in `rules.map` and stores the configured bandwidth in `params.map`.

Bandwidth examples:

```text
10mb
500kb
```

Use when: a client is consuming excessive bandwidth but should be slowed rather than blocked.

Example:

```text
LIMIT_BANDWIDTH 192.0.2.14 15mb 20m
LIMIT_BANDWIDTH 198.51.100.0/24 5mb 20m
```

### TIMEOUT

Format:

```text
TIMEOUT SOURCE_TARGET TIMEOUT_VALUE [EXPIRATION]
```

Backend: HAProxy

Protocol support: HTTP-visible only.

Effect: applies a shorter backend response timeout for the source target.

Technical behavior: HAProxy maps the source target to `T_OUT` in `rules.map` and stores the timeout value in `params.map`.

Use when: a client appears to trigger requests that should be abandoned faster under pressure.

Example:

```text
TIMEOUT 192.0.2.15 5s 15m
TIMEOUT 203.0.113.0/24 5s 15m
```

### LIMIT_RATE_SLOW

Format:

```text
LIMIT_RATE_SLOW SOURCE_TARGET [EXPIRATION]
```

Backend: HAProxy

Protocol support: HTTP-visible only.

Effect: applies the HAProxy rate-reject policy for the source target.

Technical behavior: HAProxy maps the source target to `RATE_REJ` in `rules.map`. The current HAProxy configuration denies matching HTTP requests with status `429`.

Use when: a client is making excessive application-layer requests but should receive an HTTP rate-limit response instead of a network-level block.

Example:

```text
LIMIT_RATE_SLOW 192.0.2.16 10m
LIMIT_RATE_SLOW 198.51.100.0/24 10m
```

### BUSY_DEFLECTION

Format:

```text
BUSY_DEFLECTION SOURCE_TARGET [EXPIRATION]
```

Backend: HAProxy

Protocol support: HTTP-visible only.

Effect: applies the HAProxy busy policy for the source target.

Technical behavior: HAProxy maps the source target to `BUSY` in `rules.map`. The current HAProxy configuration denies matching HTTP requests with status `503`.

Use when: the service is under pressure and a source should be pushed away with a temporary busy response.

Example:

```text
BUSY_DEFLECTION 192.0.2.17 5m
BUSY_DEFLECTION 203.0.113.0/24 5m
```

### LIMIT_ENDPOINT_RATE

Format:

```text
LIMIT_ENDPOINT_RATE IP RATE ENDPOINTS [EXPIRATION]
```

Backend: HAProxy

Protocol support: HTTP-visible only.

Effect: limits request rate from one individual source IP only when that source hits specific HTTP path prefixes.

Technical behavior: HAProxy maps the IP to `ENDPOINT_RATE` in `rules.map`, stores the readable rate in `params.map`, and stores `IP|PATH_PREFIX` keys in `endpoint-rates.map`. The HAProxy frontend tracks request rate with a 10-second stick-table window and returns HTTP `429` when the source exceeds the normalized endpoint threshold.

CIDR support: not currently supported for this rule. Use an individual source IP.

Rate examples:

```text
10/second
120/minute
```

Endpoint examples:

```text
/login
/api/export,/api/search
/mcp/tools
```

Use when: one route or endpoint group is being abused, but the same source should remain able to access unrelated routes.

Example:

```text
LIMIT_ENDPOINT_RATE 192.0.2.18 10/second /login,/api/export 15m
```

## Decision Guidance

In TCP or TLS-passthrough mode, only use rules marked with TCP/TLS-passthrough
support in the Rule Support Matrix. Do not offer or emit HTTP-visible-only rules
for opaque TCP traffic.

Use NFTables rules for severe or transport-level abuse:

- `DROP`: confirmed hostile source target, no response needed.
- `REJECT`: confirmed unwanted source target, immediate failure is preferred.
- `LIMIT_CONCURRENT`: too many simultaneous connections.
- `LIMIT_CONN_RATE`: too many new connections over time.

Use HAProxy rules for application/proxy-level shaping:

- `LIMIT_BANDWIDTH`: source target is using too much bandwidth.
- `TIMEOUT`: source target is triggering slow or expensive backend responses.
- `LIMIT_RATE_SLOW`: source target should receive rate-limit style responses.
- `BUSY_DEFLECTION`: source target should receive busy/unavailable style responses.
- `LIMIT_ENDPOINT_RATE`: individual source IP should be rate-limited only on specific HTTP path prefixes.

Use HTTP-visible-only rules when HAProxy can inspect decrypted HTTP traffic:

- Plain HTTP traffic is supported for these rules.
- HTTPS traffic is supported when TLS is terminated at HAProxy.
- TLS passthrough is not sufficient for these rules.

## Operational Notes

- A source target may have multiple active rules when layered containment is needed.
- If duplicate rules of the same type are written for the same source target, the newest rule should replace the previous rule of that type.
- Policy-manager keeps rule state across the relevant NFTables and HAProxy backends and evicts expired rules from each backend as needed.
- Permanent rules have no expiration and remain in effect until replaced or reset.
- Temporary rules expire automatically based on their expiration argument.
- The proxyble-rule-agent timer runs every minute to purge expired rules even when no new rules arrive.
- Use the least severe effective rule first when the classification is uncertain.
