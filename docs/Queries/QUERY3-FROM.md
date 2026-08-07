FROM
====

Updated November 9, 2024

The FROM clause is mandatory and it sets the data sources for the query, from which data can be referenced in conditions and in selected fields.

What types of data sources can a query have?

1.  WINDOWS: you can select data from any window(s) in RioDB. A query can involve multiple windows.
2.  STREAMS: You can select data from any stream in RioDB. But only one stream (whichever is listed first) will drive the query.

In RioDB, each time the stream receives a new message, all queries associated with that stream will be executed. However, a query can only be associated with one stream.\
Clarifying. Suppose you have a stream of issues reported by phone and another stream of issues reported by email. You may create a query that involves windows and aggregations from both streams in the same query. However, the query can be set to be executed everytime there's a new message from the phone stream, OR every time there's a new message from the email stream, but not both. If you need executions for both, then you need to create two separate queries, one driven by the phone stream, and the other driven by the email stream.

Unless the stream is explicitly specified, RioDB tries to guess the driving stream for a query. For example, if you are only selecting data from one window, you need not to specify the stream, as RioDB will automatically include the stream that feeds values to that window as the driving stream to execute your query.

### Syntax

Data sources are separated by commas. Newlines are ignored, but useful for code readability:

```
FROM <source 1>,
     <source 2>,
     <...>,
     <source n>
```

Sources may have an alias to simplify conditions and selected references. FROM aliases are bare aliases only. `AS` is not supported in the FROM clause.

```
FROM <source 1> a,
     <source 2> b,
     <...>,
     <source n> c
```

If a stream or window is given an alias in FROM, that alias becomes mandatory everywhere else in the query. Do not mix the original source name and the alias.

### Example

```
SELECT ...
FROM my_stock_stream s,
     last_100_bids_on_tsla t,
     last_100_bids_on_appl
```

#### Using aliases:

```
SELECT ...
FROM my_stock_stream s,
     last_100_bids_on_tsla t,
     last_100_bids_on_appl a
```

Referencing aliases is subsequently allowed in selected fields:

```
SELECT t.SUM, a.SUM
```

Referencing aliases is subsequently allowed in conditions:

```
WHEN t.SUM > a.SUM
```

Both of these are valid:

```
SELECT count
FROM my_window
WHEN count > 10;
```

```
SELECT a.count
FROM my_window a
WHEN a.count > 10;
```

This is invalid because `my_window` has alias `a`, so the alias must be used:

```
SELECT count
FROM my_window a
WHEN count > 10;
```

### Partitioned windows in queries

Partition lookup is automatic. There is no syntax to manually call a specific partition by key.

For example, if the current stream message has `ip_address = '4.5.6.7'`, then every partitioned window in the query that is partitioned by `ip_address` automatically references its `4.5.6.7` partition. If three windows `a`, `b`, and `c` are all partitioned by `ip_address`, references such as `a.COUNT`, `b.AVG`, and `c.SUM` all use the partition matching the current message's `ip_address`.

If a query needs to output the partition key, select the stream field:

```
SELECT concat('LIMIT_CONN_RATE ', haproxy_tcp_stream.ip_address, ' 25/second 10m')
FROM haproxy_tcp_stream,
     ip_conn_10s c
WHEN c.COUNT > 200
OUTPUT local(
    target_stream 'rule_queue'
)
SLEEP 10m ON PARTITION c;
```

