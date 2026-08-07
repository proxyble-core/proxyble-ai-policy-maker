Create Stream
=============

The CREATE STREAM command is used for defining a stream in RioDB. A stream is a data source that RioDB will use to capture data stream traffic. It relies on an *INPUT PLUGIN*. The input plugin TYPE (TCP, UDP, HTTP, KAFKA, etc.) will start listening on ports or will do whatever is necessary to acquire the stream data for RioDB to process it.

HAProxy ships access logs via UDP, so in the context of Proxyble, which uses the HAProxy component, RioDB stream will be listening for access log messages by creating streams with the UDP input plugin.

RioDB can also have internal streams, which listen for internal traffic. This allows a query to post data (when conditions are met) to an internal stream for layered processing. This will be used in the Proxyble Core environment. A primary stream in RioDB receives access logs from HAProxy via UDP. A secondary stream, internal to RioDB, receives rules that need to be written to an inbox file for proxyble-rule-manager. 

With that, only two types of stream inputs are used for Proxyble: UDP input and internal input.

### Syntax for creating a STREAM object

```
CREATE STREAM <stream name> (  # 1
   <field_name>  <data_type>,
   <field_name>  <data_type>,
   ...
   <field_name>  <data_type>
)
INPUT <input plugin name> (    # 2
   <parameter>  <value>
   <parameter>  <value>
   ...
   <parameter>  <value>
)
PARSER <parser plugin name> (  # 3
   <parameter>  <value>
   <parameter>  <value>
   ...
   <parameter>  <value>
);
```

Numbered items explained:

1.  The stream must be given a name so that it can be referenced by queries. The name is alphanumeric, no spaces or special characters, and cannot be a reserved word. In parenthesis, you must specify the fields and datatypes, normally `string` or `number`. A field may also be declared as `TIMESTAMP` when it should feed RioDB's internal message timestamp.
2.  The stream must specify an INPUT plugin. This will configure RioDB to process incoming data. INPUT plugins can be HTTP, TCP, UDP etc.  
3.  The stream should optionally specify a PARSER plugin. By default, RioDB uses tab-delimited parser. If you need a different parser, then specify what parser plugin to use.

> Note, an instance of RioDB can process multiple streams.

### Proxyble schema selection

For Proxyble, the RioDB stream schema is chosen together with the HAProxy `log-format`.

When creating a threat-detection solution, first decide which fields HAProxy must expose for that threat. Then define the RioDB stream with matching fields in the same order expected by the parser. If HAProxy emits only TCP-level fields, the RioDB stream should define only those TCP-level fields. If HAProxy emits HTTP-visible fields such as method, path, status code, user, or response timing, the RioDB stream should define those fields.

It is valid for HAProxy to emit extra fields and for the parser to discard them with `!` in the log parser or `skip_fields` in the delimited parser, but the lowest-friction and highest-throughput design is to emit only the fields needed by the selected detections.

If Proxyble is behind a trusted upstream proxy, consider logging a trusted real-client field such as forwarded-for, user, API key, tenant, or session identifier. Partition windows by the field that best identifies the actor being measured, while remembering that Proxyble policy rules currently enforce against supported source targets unless a rule type explicitly supports something else.

### About stream message timestamp. 

Every stream message has a hidden field for timestamp that RioDB uses internally to add/remove messages from sliding windows. Currently, it's not possible to SELECT this hidden timestamp value. Maybe in the future. But it's possible to call the SYSDATE() function to get the current system clock.

Sometimes, you may want the stream message timestamp to use the timestamp provided with the incoming data. For example, if RioDB is ingesting syslogs, you may want to parse the syslog timestamp field and use that as the internal message timestamp, so that messages move in and out of sliding windows based on the original syslog timestamp, instead of the RioDB system clock timestamp.

To do this, we have to indicate in the CREATE STREAM statement which field should feed the message TIMESTAMP, including the date format for the conversion. The syntax is as follows:

```
CREATE STREAM <stream name> (  # 1
   <field_name>  TIMESTAMP <optional FORMAT> ,
   <field_name>  <data_type>,
   ...
   <field_name>  <data_type>
)
INPUT <input plugin name> (    # 2
   <parameter>  <value>
   <parameter>  <value>
   ...
   <parameter>  <value>
)
PARSER <parser plugin name> (  # 3
   <parameter>  <value>
   <parameter>  <value>
   ...
   <parameter>  <value>
);
```
Numbered items explained:

1.  The stream must be given a name so that it can be referenced by queries. The name is alphanumeric, no spaces or special characters, and cannot be a reserved word. In parenthesis, you must specify the fields and datatypes.\
    One of the fields can be specified as the TIMESTAMP field for time-sensitive windows. If none is specified, then messages will be tagged with the timestamp from the system clock.
2.  The stream must specify an INPUT plugin. This will configure RioDB to process incoming data. INPUT plugins can be HTTP, TCP, UDP etc.
3.  The stream should optionally specify a PARSER plugin. By default, RioDB uses tab-delimited parser. If you need a different parser, then specify what parser plugin to use.

Example specifying the timestamp field, and it's date format:

```
CREATE STREAM my_udp_stream (
  time             TIMESTAMP 'yyyy-mm-dd hh24:mm:ss',
  symbol           STRING,
  bid              NUMBER
)
INPUT udp(
    port 5000
)
PARSER delimited (
    delimiter ','
);
```

Example specifying the timestamp field, which is in LONG milliseconds since epoch:

```
CREATE STREAM stock_bids (
  time_epoch  TIMESTAMP,
  symbol      STRING,
  bid         NUMBER
)
INPUT udp(port 5000);
```





## Examples

Let's create a stream called "haproxy_tcp_stream". 
It has some fields being provided by the HAProxy access log, which HAProxy is draining into a UDP sink. HAProxy is configured to format the TCP access log as follows:

```
global
    log 127.0.0.1:5244 format raw local0

...
log-format "%ci %U %B %Tt %[sc_conn_cur(0)]"
```

The input is "UDP", with the "port" parameter set to 5244, the default for Proxyble setup.
A timestamp field is not defined, so the system clock will determine the message timestamp by which it enters and leaves sliding windows. The parser is not "delimited" nor "json". It's "log", a custom parser function from RioDB. It basically shows the 5 field separated by a space with a new-line at the ending.

```
CREATE STREAM haproxy_tcp_stream (
        ip_address string,
        bytes_uploaded number,
        bytes_sent number,
        session_time_ms number,
        concurrent_conn number
)
INPUT UDP(port 5244)
PARSER log(
        pattern '* * * * *
'
);
```

In the example below, we create a stream that will receive internal traffic from upstream queries in RioDB. A timestamp field is not defined, so the system clock will determine the message timestamp by which it enters and leaves sliding windows. It can be useful for processing data before sending them to proxyble-rules-agent.

```
create stream rule_queue (
        line string
)
INPUT local;
```



> Note, IF A PARSER PLUGIN IS NOT PROVIDED, RioDB deploys tab-delimited parsing by default.

