
# Introduction

RioDB is an ultra-fast data stream processing engine. You submit query statements to analyze unbounded (endless) data streams. Your queries run continuously, never-ceasing, and indefinitely against the stream. When it finds what you're looking for, it triggers a user-defined action, like notifying an application or observability dashboard. (Think cyber surveillance, fraud detection, infrastructure monitoring, social media mentions, market thresholds, etc.)



## RioSQL Basics

RioSQL (RioDB Stream Query Language) is not the same as standard SQL (Structure Query Language).  

RioSQL is case-insensitive, except for hard-coded string values that you pass *'quoted'*. Hardcoded strings must use single quotes, never double quotes.

Each statement is terminated with a semi-colon ';'

Just like standard SQL, new lines, consecutive spaces or tabs are ignored. You can write your statements with a new line for each clause, or cram the entire statement in one single line, both work. 

Comments begin with "#" sign. Inline comments are valid and useful, but the rest of the line remains a comment. RioSQL cannot resume parsing SQL later on that same line after `#`.

The general philosophy of RioSQL is not to write some kind of client application that queries RioDB (as your would with traditional databases and JDBC, etc.). The main goal is to give RioDB a query and let it run the query continuously and indefinitely, never-ceasing, and RioDB will notify you (or trigger some action) whenever the query runs into a matching scenario, and RioDB will continue to run the query after that, until told to stop.

Each time a message is received in the data stream, RioDB re-executes the queries again. So if the message stream receives 1000 messages per second, RioDB runs queries 1000 times per second. Do not worry, this is not a slow database.

The Proxyble application will not be sending RioSQL commands to RioDB at runtime. RioDB does have an API that could create streams, windows, and queries, but Proxyble runs RioDB with the API disabled to reduce the attack surface of the security product.

Instead, Proxyble writes `.sql` files to the RioDB `sql` directory and restarts RioDB. RioDB loads only files with the `.sql` extension in that directory, and only during RioDB startup. Files are loaded in alphabetical order. Dependencies must be created before the objects that depend on them: streams before windows that read those streams, and windows before queries that read those windows.

Recommended file naming:

```
01-streams.sql
02-windows.sql
03-queries.sql
```

It is also valid to interleave dependent groups, such as stream A, windows for stream A, queries for stream A, then stream B, windows for stream B, queries for stream B. The important rule is dependency order.

## Creating RioSQL statements

The typical shape of data processing with RioDB is to crate at least one stream, maybe some sliding windows (optional), and queries.

### Stream
The "stream" object is the datasource that receives data. It basically holds two records: The current message received, and the previous one before that.

### Window
Windows are like database views. In order to analyze data aggregations over time, we use sliding windows and query based on those sliding windows. Windows can be bound by time (such as messages in the last 4 minutes) or bound by quantity (such as the last 400 messages). IMPORTANT: A window contains only one row, so all of its columns are aggregate functions. Comparing to RDBMS databases, it's like creating a VIEW where all columns are SUM, AVERAGE, MAX, MIN, in a way that if you query the view, there is only one single row in it. 

### Query
Queries are executed every time a message is received in the stream. When conditions are met, they are configured to trigger an action, which we call the OUTPUT PLUGIN. 



## Brief examples

### single message query

A view udp_message points to the most recent message received. So if we need to detect a single message (without aggregation), we can simply do
SELECT ...
FROM udp_message
WHEN udp_message.response_code = 404;

Note, RioSQL uses "WHEN" instead of "WHERE". 

### aggregations:

in RioDB, windows are basically views from the stream. However, with one big caveat: Windows must have only 1 row. Therefore, all columns must be aggregations. Compared to Oracle RDBMS, it would be similar to doing something like:

create view udp_last_60_secs as(
    select
        count(*) as count,
        count(distinct(user)) as distinct_users,
        sum(bytes_received) as total_bytes_received,
        max(response_time_ms) as max_response_ms
    from udp
    where udp.timestamp > sysdate - (60 / 86400) 
);

group by is not needed because every column is aggregated. 

In RioDB, the windows (or views) can only be created for one value at a time. So if you want to aggregate bytes_received and response_time_ms, you will need two windows, because each window tracks only one source field. The aggregation is called out by the "RUNNING" clause. The syntax is like this:

CREATE WINDOW udp_bytes_received_60_secs
RUNNING sum
FROM udp_stream.bytes_received
RANGE 60s;

CREATE WINDOW udp_bytes_received_60_secs
RUNNING max
FROM udp_stream.response_time_ms
RANGE 60s;

windows can run multiple aggregations for the same field, such as:

CREATE WINDOW udp_bytes_received_60_secs
RUNNING max, min, sum
FROM udp_stream.bytes_sent
RANGE 60s;


windows can have conditions, such as:

CREATE WINDOW udp_bytes_received_60_secs
RUNNING max, min, sum
FROM udp_stream.bytes_sent
WHEN method = 'GET' OR method = 'POST'
RANGE 60s;

Window range can be from a past time to another past time, for example, ranging from 60 seconds ago to 10 segonds ago:
CREATE WINDOW udp_bytes_received_60_secs
RUNNING max
FROM udp_stream.bytes_sent
RANGE 60s
OFFSET 10s;

Multiple windows can be used in a single query.

RioDB does not have `COUNT_IF`. The `count` aggregate counts all values that enter a window. To count only matching records, either create a conditional window with `WHEN`, or use an expression that returns 1 for a match and 0 otherwise, then read `sum`.


### queries

Now we can create queries that query the windows like this:

select concat(udp_stream.source_ip, ' BUSY_DEFLECTION 30m')
FROM  udp_bytes_received_60_secs
WHEN udp_bytes_received_60_secs.max > 300000;

for anomaly detection, we usually need a longer duration window as the baseline, and a shorter duration window as the current situation, and compare the values:


select concat(udp_stream.source_ip, ' BUSY_DEFLECTION 30m')
FROM  udp_stream,
      udp_bytes_received_300_secs baseline, 
      udp_bytes_received_10_secs recent
WHEN recent.sum > baseline.sum * 5;

So in the example above, we assume 2 windows have been created previously, one tracking the sum of bytes_received in the last 300 seconds - the baseline - and the other tracking the sum of bytes received in the last 10 seconds - the recent situation. 
If the recent volume is more than the baseline * 5, then we obviously have a massive spike. So we select that as what we are trying to detect.  

