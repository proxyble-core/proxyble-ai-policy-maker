Data Windows
============

In RioDB, a Window is a bounded segment of data records passing through the stream. So if the stream is an unbounded (endless) series of data records, a window is a bounded segment of that series.

For example:

Given a stream of HTTP access logs, a window could summarize aggregations for requests processed during the last 10 seconds, or last 10 minutes, etc.


All windows in RioDB are processed as sliding-windows. This means that if the stream receives 1000 logs per second, the windows self-update 1000 times per second, updating once per request received, and queries are executed right after.

 IMPORTANT: A window contains only one row, so all of its columns are aggregate functions. Comparing to RDBMS databases, it's like creating a VIEW where all columns are SUM, AVERAGE, MAX, MIN, in a way that if you query the view, there is only one single row in it. So when querying a window, it only has one single row, and all columns are aggregations. 
