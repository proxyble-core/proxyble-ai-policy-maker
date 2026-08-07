Create Query
============

Updated November 9, 2024

The SELECT ... FROM ... statement is used to initiate a query in RioDB.


### Syntax

Queries don't have a "name". They have an id number.

```
SELECT <comma separated fields>
FROM <comma-separated windows or streams>
WHEN <conditions>
OUTPUT <plugin settings for trigger>
FORMATTER <plugin settings for output formatting>
LIMIT <integer to expire query after n triggers>
SLEEP <integer value><time unit>
```

Details:\
SELECT -- required -- fields to be returned when conditions are met.\
FROM -- required -- data sources (streams or windows) for the query.\
WHEN -- optional -- conditions upon which the query should trigger a hit. Without it, every stream message has conditions met, always a hit.\
OUTPUT -- optional -- PLUGIN that will handle the trigger actions when conditions are met. Without it, RioDB assumes this is a one-time query.\
FORMATTER -- optional -- PLUGIN that formats selected fields before OUTPUT handles them. Proxyble normally does not use a FORMATTER because rule lines are plain text.\
LIMIT -- optional -- force the query to expire after *n*-triggered actions (in other words, expire the query after conditions are met *n* times).
SLEEP -- optional but highly recommended -- cool-off period after a triggered action (in other words, after conditions are met).

For Proxyble, analytical queries should normally include OUTPUT and SLEEP, should not use LIMIT, and should omit FORMATTER unless a downstream integration requires a non-default format.

### Example

This is a very basic example.

```
SELECT symbol, count, min, max
FROM   last_100_bids_on_tsla
WHEN   max > min * 1.01
OUTPUT stdout
LIMIT  100
SLEEP  1m;
```

Explanation:\
Assuming we have a window called last_100_bids_on_tsla, which is populated with some 'TSLA' stock data coming from some stream (which is not mentioned in the query), and the window running COUNT, MIN and MAX aggregations, this query will:

SELECT the symbol (which is always 'TSLA'), the count (which is always 100), the min (smallest bid in the last 100), and the max (highest bid in the last 100)

FROM the window named last_100_bids_on_tsla. Assuming this window is populated whenever the stream receives a record of bid on "TSLA", this query will be executed each time this occurs.

WHEN the max aggregation in the window is greater than the MIN aggregation multiplied by 1.01

OUTPUT will be sent to the stdout plugin, which basically prints the selected fields onto the terminal session where RioDB is running

LIMIT will force RioDB to expire (remove) this query after the conditions are met (trigger fired) 100 times.

SLEEP will suspend the query for 1 minute each time the conditions are met, preventing a flood of triggers.

