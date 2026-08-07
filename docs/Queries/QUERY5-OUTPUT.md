Query OUTPUT
============

Updated November 9, 2024

The OUTPUT clause indicates what plugin should handle the output whenever triggered by a query.\
RioDB uses plugins to direct the output action. This enables additional plugins to be added and increase integration options without having to modify the RioDB core.

The OUTPUT clause is optional. If a query does not have the OUTPUT clause, then the query is interpreted as a on-time query. Instead of being deployed to run continuously, the query will return a one-time result if conditions are ever matched before the RioDB API times out.

> Note, one-time queries are also executed each time a stream message is received, and they will continue to be executed until conditions are met, or the RioDB API times out, whichever occurs first. If a stream is not receiving messages, the API will just timeout eventually.

The OUTPUT must indicate what plugin to be used. The plugin must have been previously installed. (More information about installing plugins can be found in the plugins pages.)

Each plugin is different. Therefore, the OUTPUT clause is followed by plugin-specific configuration provided within parenthesis.

At the time of this writing, RioDB queries can only have ONE output. But there are plans to support multiple outputs triggered by the same query.

For Proxyble, analytical queries should output one plain-text policy rule line to the local `rule_queue` stream. RioDB treats policy names such as `LIMIT_CONN_RATE`, `LIMIT_RATE_SLOW`, and `DROP` as ordinary hardcoded strings. The exact supported rule names and argument formats are defined by `proxyble-ai-policy-maker/proxyble-policy-rules-reference.md`, not by RioDB.

Choose a rule that matches the visibility mode. In TCP or TLS-passthrough mode, do not emit HTTP-visible-only rules such as `LIMIT_RATE_SLOW`, `BUSY_DEFLECTION`, `LIMIT_BANDWIDTH`, `TIMEOUT`, or `LIMIT_ENDPOINT_RATE`. Use TCP/L4-compatible rules such as `DROP`, `REJECT`, `LIMIT_CONCURRENT`, or `LIMIT_CONN_RATE`.

### Syntax

Without plugin-specific configuration:

```
OUTPUT <plugin name>
```

Now with plugin-specific configuration properties. Newlines are ignored, but useful for code readability:

```
OUTPUT <plugin name> (
    <property 1> <value 1>
    <property 2>
    <property 3> <value 3>
    <...> <...>
    <property n> <value n>
)
```

Plugin parameters do not require commas. The official style is one parameter per line, indented. Some plugin parameters are standalone flags and have no value after them.

For LOCAL output, RioDB currently passes one string to the target local stream. It does not pass serialized multi-column output. If a local stream needs structured content, select one string and have the target stream parse or deserialize that string. For Proxyble, always select one `concat(...)` rule line because `rule_queue` has one `line string` field.

### Example

STDOUT is an example of an output plugin that does not require any properties. STDOUT is only available for on-prem deployments.

```
SELECT ...
FROM ...
WHEN ...
OUTPUT stdout;
```

The HTTP output plugin requires properties:

```
SELECT ...
FROM ...
WHEN ...
OUTPUT HTTP (
    url 'http://localhost:2338'
    method 'POST'
    content_type 'text/plain'
    delimiter ','
);
```

More OUTPUT plugins are documented in the Plugins -> OUTPUT documents
