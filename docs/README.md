# RioDB Docs

This folder contains instructions on how to write SQL statements for RioDB, RioSQL.

`AI-RIOSQL-QUICKSTART.md` is the first file AI assistants should read before writing Proxyble RioSQL.

Intro/INTRODUCTION.md is a brief introduction to RioSQL.

And then we have other folders for "Streams", "Windows", "Queries", "Functions", "Plugins", and "Proxyble".

For Proxyble-specific threat detection guidance, start with `AI-RIOSQL-QUICKSTART.md`, then use `Proxyble/THREAT-DETECTION-PLAYBOOK.md` and `../proxyble-policy-rules-reference.md` as references.

## Proxyble

RioDB is distributed as an optional part of the Proxyble application. 
Proxyble is a cybersecurity application that monitors network traffic and dynamically creates security rules on-the-fly based on analytics. 

Proxyble has 4 components:
HAProxy - an open source software that serves as a proxy server and rules enforcer, also capturing access logs. 
NFTables - an open source software that serves as a kernel-level rules enforcer.
RioDB - a real-time data stream analytics engine that analyzes captured access logs. 
proxyble-rules-agent - a small program that maintains rules and their state.


### The proxyble workflow:

1. Clients make requests to an API protected by Proxyble. 
2. Proxyble's HAProxy component sits between the client and the API as a reverse proxy layer. HAProxy serves the request and exports access logs to a UDP sink, configured to ship access logs to localhost port 5244 using UDP protocol. If Proxyble is configured for TCP mode, the access log can contain TCP basic request/response information. If Proxyble is configured for HTTP or HTTPS mode with TLS terminated at HAProxy, then the access log can contain HTTP details. For high-throughput environments, limit the access log format to only the fields needed by RioDB analysis.
3. RioDB receives the access logs as an unbounded data stream. When queries detect a threat that needs to be remediated, RioDB writes a rule to an inbox file on the local host. 
4. proxyble-rules-agent is a small program that detects when the inbox file has updates. It then reads the file to gather rules proposed by RioDB, and applies those rules, some to HAProxy and others to NFTables depending on the type of rule. 

### The role of RioDB

RioDB analyzes traffic data in the Proxyble ecosystem.
Sliding-windows in RioDB can be configured to create bounded summaries, such as requests received in the last few seconds, minutes, or hours. Queries run continuously on a per-request rate. If the access log reports 1000 requests per second, queries are executed 1000 per second.

Information about creating RioDB objects (streams, windows, queries) are provided in more details in the subfolders of this workspace. This page only has some basic examples.

### SQL file deployment

For Proxyble, generated RioSQL must be written as `.sql` files in RioDB's `sql` directory. RioDB loads those files only when the RioDB service starts or restarts. Files without the `.sql` extension, or files outside the `sql` directory, are not loaded.

Startup file loading is alphabetical. Create dependencies first: streams before windows that use them, and windows before queries that use them. A simple safe naming pattern is:

```
01-streams.sql
02-windows.sql
03-queries.sql
```

RioDB has an API that can create streams, windows, and queries, but Proxyble runs RioDB with the API disabled to reduce attack surface. Future Proxyble tooling should assume file-based deployment plus RioDB restart.

### Typical RioDB processing workflow with basic examples - For proxyble

The typical analysis workflow within RioDB, for Proxyble goes like this:

1. A stream object is configured to receive access logs via UDP port 5244. It then parses the log message into a message object that has different fields. Some fields are "number" and others are "string". The stream and parser have to be configured to do this.

```
# a stream that opens UDP port for receiving logs from HAProxy.
# this is configured for port 5244 and TCP log format.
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

2. RioDB then passes the message object through all window objects. These windows summarize aggregations for a bounded segment of the traffic, such as all requests processed in the last 5 minutes. 
 IMPORTANT: A window contains only one row, so all of its columns are aggregate functions. Comparing to RDBMS databases, it is like creating a VIEW where all columns are SUM, AVERAGE, MAX, MIN, in a way that if you query the view, there is only one single row in it. So when querying a window, it only has one single row, and all columns are aggregations. 

```
# Window counting TCP log messages per source IP during the last 10 seconds.

CREATE WINDOW ip_conn_10s
RUNNING count
FROM haproxy_tcp_stream.ip_address
PARTITION BY ip_address
  EXPIRE 30m
RANGE 10s;
```


3. After the message is passed through all windows and they all have been updated, RioDB executes all queries to see if any conditions are true. If a query's conditions are met, it automatically triggers an action. In this case, the query selects the source `ip_address` field from the stream message and concatenates it with hardcoded text that declares a remediative security rule. When the query conditions are met, the selected text, or remediative security rule text, is automatically sent to a local stream within RioDB. RioDB allows for the output of one stream to be sent to the input of another stream, which we refer to as a local stream. A second stream in RioDB listens for internal messages instead of UDP traffic. The internal stream is called `rule_queue`. 

```
# query: If recent data skyrockets in TCP mode, issue an L4-compatible rate rule.

SELECT  concat('LIMIT_CONN_RATE ', haproxy_tcp_stream.ip_address, ' 25/second 10m')
FROM    haproxy_tcp_stream,
        ip_conn_10s c
WHEN    c.count >= 250
OUTPUT  local(
        target_stream 'rule_queue'
)
SLEEP   10m ON PARTITION c;
```

4. The RioDB `rule_queue` receives rules that need to be handed to proxyble-rules-agent and writes them to the inbox file. Just like any stream in RioDB, it creates a message object and passes it through windows and queries again. A query reads incoming rule strings. The query has no `WHEN` clause, so every line is a match. The file output plugin batches writes with `cooldown_ms`.

```
# A single local queue to receive rules that should be published to proxyble-rule-agent.

create stream rule_queue (
        line string
)
INPUT local;

# Messages received in the local stream get written to /var/spool/proxyble/rules/inbox.tmp
# the "file" output plugin has a cooldown_ms parameter. We use it to batch floods of requests.

select  line
from    rule_queue
output file(
        directory '/var/spool/proxyble/rules'
        file_name 'inbox.tmp'
        cooldown_ms 3000
);
```
