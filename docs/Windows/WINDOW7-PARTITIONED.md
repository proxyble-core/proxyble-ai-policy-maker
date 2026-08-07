Partitioned Windows
===================

Partitioned Windows track statistics separately for individual keys.  
For example, assuming you have a stream message that contains HTTP requests from a source ip_address, a partitioned window can summarize aggregations for each individual ip_address. Instead of manually defining a window for each key, you can define a window once that is partitioned by the key field and let RioDB track the stats of each key separately.  
Optionally, you may want to drop a partition (or a particular key) from your window if it hasn't posted any messages with that key in a while. An example would be if you are tracking requests during a user's session, and after a user has not shown any activity for a while, maybe you want to drop that user session stats to save RAM.


### Syntax

The following clause is added to the CREATE WINDOW statement:
```
PARTITION BY <symbol>
```

`PARTITION BY` accepts only a stream field. It does not accept expressions such as `lower(user)` or `concat(tenant, '-', user)`. If this becomes important for Proxyble threat detection, RioDB needs an enhancement for expression-based partition keys.

The EXPIRE clause is optional and must be a positive integer followed by one character, which may be *s* seconds, *m* minutes, *h* hours, *d* days.

```
PARTITION BY <symbol>
    EXPIRE <time integer><time unit>
```

### Example

A window below tracks the last 1000 http requests for each individual user. The running aggregations MIN, MAX, AVG, and SLOPE will be applied to the bytes_sent for each user alone. If 1000 unique users are making requests, this window will have 1000 partitions, each partition tracking data for each user.

```
CREATE WINDOW last_1000_request_bytes_by_user
RUNNING min, max, avg, slope
FROM haproxy_http_stream.bytes_sent
PARTITION BY user
RANGE 1000;
```

In the example below, we add an EXPIRE clause, so that the partition can be deleted if the user hasn't made any requests in 10 minutes. If the user returns with new requests, a new partition will start from zero.

```
CREATE WINDOW last_1000_request_bytes_by_user
RUNNING min, max, avg, slope
FROM haproxy_http_stream.bytes_sent
PARTITION BY user
  EXPIRE 10m
RANGE 1000;
```

Important Considerations:

1.  Partition lookup is automatic. If the current stream message has `ip_address = '4.5.6.7'`, then every window partitioned by `ip_address` is automatically read from and written to the `4.5.6.7` partition. RioDB does not provide syntax to manually fetch partition X or partition Y.
2.  To output the partition key, select the matching field from the current stream message. For example, select `haproxy_http_stream.ip_address`; do not look for a `window.key` field.
3.  Each window partition is not full until enough values have been received or enough time has passed. It's possible to have some partitions that are full while others are only partially full or completely empty. Queries are executed for each partition. If only full partitions are relevant to you, then make sure you use the *"window.IS_FULL"* condition in your queries.
4.  Consider the RAM available if expecting A LOT of different keys. Every use-case is different, so the best guideline here is to monitor RAM consumption using a sample test and use it as a basis to estimate your actual scenario.

