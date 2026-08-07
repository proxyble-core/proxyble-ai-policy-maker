Window From Expression
======================

Usually, a window is populated with a field value taken directly from the stream message fields. For example, if the message has the field "bid", you can create a window to run stats using "bid". However, a window can also be populated with values from an expression (like a function). For example, suppose the stream provides you a "speed" field with values in miles-per-hour, but you want to populate the window with values converted into meters-per-second. You can populate the window with values that are pre-calculated by an expression. This can be very useful. For example, if the stream messages provide GPS x,y coordinates, but you want the window aggregate stats on the distance traveled between messages, it can be achieved using an expression.

### Access Rule

Requires WINDOW, STREAM or ADMIN role.

### Syntax

```
FROM NUMBER ( <expression returning a numeric value> )
```

```
FROM STRING ( <expression returning a string value> )
```

Scalar Functions are supported in the expression.

> Note, that the expression must contain at least one stream.field, because RioDB still needs to know what stream populates this window.\
> For example, the following will not work, since the static value provided does not tell RioDB which stream is feeding this window.

```
FROM NUMBER ( 1 )
```

### Example

```
CREATE WINDOW last_1000_reqs_response_in_seconds
RUNNING min, max, avg, slope
FROM NUMBER ( haproxy_http_stream.response_ms / 1000)
RANGE 1000;
```

```
CREATE WINDOW last_1000_reqs
RUNNING min, max, count_distinct
FROM STRING ( CONCAT( haproxy_http_stream.user, '-user' ) )
RANGE 1000;
```

Expression windows are also useful for conditional subcounts. Because `COUNT` counts all values entering a window, you can convert a condition to 1 or 0 and use `SUM` as the conditional count:

```
CREATE WINDOW auth_fail_subcount_5m
RUNNING count, sum
FROM NUMBER (to_number(decode(http_requests_stream.status_group, 'AUTH_FAIL', '1', '0')))
PARTITION BY ip_address
  EXPIRE 30m
RANGE 5m;
```

In this example, `COUNT` is all messages in the window partition and `SUM` is the number of messages whose `status_group` is `AUTH_FAIL`.

Important Considerations:\
Your expression can raise errors like division by zero, or string index out of bounds. When that's the case, RioDB logs a warning, discards the message, and skips to the next message. The warning is throttled so logs are not flooded at high throughput. You can write conditions to first check that divisors are not zero, etc.

If a message has already updated earlier windows and a later window expression fails, RioDB does not roll back the earlier window updates. For access-log analytics this is acceptable, but RioDB logs should be monitored so expression problems can be corrected quickly.

