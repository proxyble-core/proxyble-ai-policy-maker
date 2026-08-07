Output Plugins
==============

Output plugins are loaded at run-time in order to execute actions when a Query finds a match. When creating a new query, the OUTPUT clause indicates which output plugin to use.\
Additional plugins may be developed as needed.

### Included with RioDB

The following Output Plugins are available when you install RioDB:

aws_sns: Makes a request to the Amazon AWS SNS service.  
elasticsearch: Makes a request to an Elasticsearch cluster.  
http: Makes an HTTP request to an HTTP server, such as a remote API.  
stdout: Prints the requested information on the terminal session where RioDB is executed.  
tcp: Makes a TCP request.  
udp: Sends a UDP datagram.

For the Proxyble ecosystem, we only need two types of OUTPUT PLUGIN: LOCAL and FILE

## LOCAL output 

The OUTPUT set to 'LOCAL' tells RioDB that whatever columns are selected should be sent to a local stream, which is another stream in RioDB. 

LOCAL streams receive one string message, just like any other stream input. RioDB currently cannot pass serialized multi-column output from one query to a local stream. Select one string, usually built with `concat(...)`, and let the target local stream parse that string if it needs multiple fields.

For Proxyble, we configure one single local stream for flushing rules to proxyble-rules-agent application. ALL analytical queries should funnel their outputs into this single local stream. We only need one local stream for this. 

Here is an example of a query that analyzes traffic data, and when conditions are met, sends the selected columns concatenated as one single line to the local stream called 'rule_queue'. 
The local stream name 'rule_queue' is specified in the LOCAL parameter 'target_stream'.


```
# query: If HTTP request rate spikes, issue a LIMIT_RATE_SLOW policy

SELECT  concat('LIMIT_RATE_SLOW ', haproxy_http_stream.ip_address, ' 10m')
FROM    haproxy_http_stream,
        ip_req_60s recent
WHEN    recent.count >= 120
OUTPUT  local(
        target_stream 'rule_queue'
)
SLEEP   10m ON PARTITION recent;
```



## FILE output

Is used when the selected columns of a query, when the query conditions are met, should be written to a file. 

In the Proxyble ecosystem, RioDB is configured with one single query that exports ALL rules to `/var/spool/proxyble/rules/inbox.tmp`. The older `/var/tmp/rules/inbox.tmp` path is legacy.

The FILE output supports cooldown_ms, which is a parameter used to batch operations. It will write rules first to a buffer, and after the cooldown period, it will flush the buffered contents to a temp file and swap the files atomically. 

For Proxyble, we only need one query doing this. We can have many traffic analytical queries going on, but they all funnel triggered outputs to one single local stream that has one single file-writing query. 

```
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
