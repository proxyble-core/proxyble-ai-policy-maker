Concepts
========

## Baseline vs recent windows

To catch anomalies, it is common to create at least two windows:

1. A longer baseline window that measures the normal behavior.
2. A shorter recent window that measures what is happening right now.

A query can read both windows and trigger when recent behavior deviates too far from the baseline.

For Proxyble, the windows should usually be partitioned by the enforcement key, such as `ip_address`, so each client is compared against its own recent and baseline behavior.

Example of a partitioned HTTP-visible request-rate anomaly:

```
# Requests per source IP during the last 60 seconds.

CREATE WINDOW ip_req_60s
RUNNING count
FROM haproxy_http_stream.ip_address
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;

# Requests per source IP during the last 30 minutes.

CREATE WINDOW ip_req_30m
RUNNING count
FROM haproxy_http_stream.ip_address
PARTITION BY ip_address
  EXPIRE 2h
RANGE 30m;

# If one source spikes far above its own baseline, issue an HTTP-visible rate response.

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

In the query above, `recent.count` and `baseline.count` automatically refer to the partition matching the current `haproxy_http_stream.ip_address`. There is no syntax for manually fetching another partition.

## Peer comparison windows

Another anomaly pattern is comparing one client against everyone else. Create one global window that measures all traffic and one partitioned window that measures each client. Trigger when the current client's partition deviates too far from the global value.

Use this carefully: a single very large attacker can skew the global average. For Proxyble detections, prefer per-client baselines when possible.

## Choosing partition keys

Proxyble often punishes individual clients or source IP addresses. Therefore, queries should usually use partitioned windows keyed by the same value that will be used in the emitted policy rule.

When requests come through a trusted proxy service such as Cloudflare, the source IP seen by HAProxy may be the proxy IP for many clients. In that case, log and partition by a trusted real-client field, such as a validated forwarded-for header, authenticated user, API key, tenant, or session identifier. If the policy rule can only enforce against source IP, still emit a supported source target according to `proxyble-policy-rules-reference.md`.

## Counting conditions

RioDB does not have `COUNT_IF`. To count a condition inside one window, convert it into numeric 1 or 0 and use `SUM`, while `COUNT` remains the total number of messages entering the window.

```
CREATE WINDOW ip_get_ratio_60s
RUNNING count, sum
FROM NUMBER (to_number(decode(haproxy_http_stream.method, 'GET', '1', '0')))
PARTITION BY ip_address
  EXPIRE 30m
RANGE 60s;
```

Here `ip_get_ratio_60s.count` is all requests for the current IP partition and `ip_get_ratio_60s.sum` is GET requests for that same partition.
