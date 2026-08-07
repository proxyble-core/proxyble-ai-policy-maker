Conditional Window
==================

Updated November 9, 2024

Conditional windows accept values only when certain conditions are met.\
For example:

-   Window of "response_time" from *POST* requests, ignoring *GET* requests.
-   Window of "bid" on stock *TSLA*, ignoring all other stocks.
-   Window of "error_code" from *production* servers, ignoring *test* servers.

### Access Rule

Requires WINDOW, STREAM or ADMIN role.

### Syntax

```
WHEN <expression>
```

Scalar Functions are supported in the condition.

Fields may be referenced with or without a stream prefix. Use the stream prefix when there are multiple streams or when the same field name appears in more than one source.

### Example

```
CREATE WINDOW last_1000_http_post_or_test_put_reqs
RUNNING min, max, avg, slope
FROM haproxy_http_stream.bytes_sent
WHEN method = 'POST'
   OR (endpoint LIKE 'test%' AND method = 'PUT')
RANGE 1000;
```

```
CREATE WINDOW last_1000_get_or_post_reqs
RUNNING min, max, avg, slope
FROM haproxy_http_stream.bytes_sent
WHEN UPPER(method) IN ('GET','POST')
RANGE 1000;
```
same as

```
CREATE WINDOW last_1000_get_or_post_reqs
RUNNING min, max, avg, slope
FROM haproxy_http_stream.bytes_sent
WHEN UPPER(method) = 'GET'
  OR UPPER(method) = 'POST'
RANGE 1000;
```

### Conditional counts

RioDB does not have a `COUNT_IF` aggregate. A window `COUNT` counts all values that enter that window.

For memory efficiency, a common pattern is to turn a condition into a numeric 1 or 0, then run both `COUNT` and `SUM` over that value. The `COUNT` is the total number of messages in the window, and the `SUM` is the subcount for the condition.

```
CREATE WINDOW total_requests_with_get_subcount_10s
RUNNING count, sum
FROM NUMBER (to_number(decode(http_requests_stream.method, 'GET', '1', '0')))
RANGE 10s;
```

In that example, `total_requests_with_get_subcount_10s.COUNT` is all requests, and `total_requests_with_get_subcount_10s.SUM` is GET requests.

Another valid pattern is to create two windows: one unconditional total window and one conditional window such as `WHEN method = 'GET'`. That is easier to read but duplicates more data in RAM.
