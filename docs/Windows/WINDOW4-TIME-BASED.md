Time-Based Window
=================

Updated March 5, 2025

Windows with elements that span a certain time range.\
For example:

-   All messages received during the past 5 minutes.
-   All messages received during between 10 minutes ago and 5 minutes ago.

The timestamp used for this will depend on whether the STREAM definition in RioDB has a field assigned as the message timestamp or not. If there is one, then the timestamp field will be used to determine when message values enter and leave the window. If the stream definition does NOT have a field assigned as timestamp, then RioDB will rely on the system clock, and message values will be inserted into and evicted from the window based on the system clock.

> Note, using a timestamp value from the stream message is almost always more precise. Using the system clock will not compensate for network transmission delays, and system timestamp on messages will be off by a few milliseconds.

The range can optionally begin after a desired offset. For example, let's say that from the messages received in the past 10 minutes, you want a window range span that starts 5 minutes ago and ends 10 minutes ago. This means that messages received during the past 5 minutes do not enter the window, yet, but wait until they become 5 minutes old to enter the window. This is achieved using the OFFSET clause, which is optional.

### Access Rule

Requires WINDOW, STREAM or ADMIN role.

### Syntax

The range number followed by *s, m, h, or d* will set the window as a window of time.\
*RANGE 30s* means a window of 30 seconds.\
*30m* means 30 minutes.\
*30h* means 30 hours.\
And *30d* means 30 days.\
That will be the time span of the window.

```
RANGE <positive integer><character representing time unit>
```

With the optional OFFSET clause:

```
RANGE <positive integer representing window span><time unit>
OFFSET <positive integer representing offset span><time unit>
```

Do not use the obsolete `RANGE 60s-10s` notation. Current RioDB uses `RANGE <span> OFFSET <offset>`.

### Example

Create a window spanning the past 5 minutes of requests, summarizing aggregations for the bytes_sent field of the stream:

```
CREATE WINDOW last_5min_reqs
RUNNING min, max, avg, slope
FROM haproxy_tcp_stream.bytes_sent
RANGE 5m;
```

Using OFFSET clause, a window with a 10-minute span that ignores the most recent 4 minutes:

```
CREATE WINDOW last_4min_to_14min_reqs
RUNNING min, max, avg, slope
FROM haproxy_tcp_stream.bytes_sent
RANGE 10m
OFFSET 4m;
```

Important considerations:

1.  The window is not full until enough time has passed to cover the range since window creation. For example, if you create a window with range of 5 minutes, it will take 5 minutes for the window to be considered full. Queries are executed on ALL existing windows, even before enough time has passed to consider the window full. If only full windows are relevant to you, then make sure the condition *"WHEN my_window.IS_FULL"* to your queries.
2.  Consider the RAM available if expecting windows containing A LOT of data. Every use-case is different, so the best guideline here is to monitor RAM consumption using a sample test, and use it as a basis to estimate your FULL window scenario.

> Note, Fixed-Size windows outperform Time-Based windows both in throughput and saving memory. FOR EXAMPLE, if you need to check that the COUNT of requests received during 1 minute doesn't exceed 100, it's best to create a window of fixed size 100, FROM a stream field that provides timestamp in milliseconds, and checking if the difference between the FIRST and LAST items in the window have less than 1 minute in time lapse. This way you catch the condition while keeping the window to only 100 elements in memory. This is obvious. If the stream sends 1 million records per second, a time-based window of 1-minute will also catch the condition but it will soon have many millions of elements in memory awaiting the 1-minute eviction mark. 

