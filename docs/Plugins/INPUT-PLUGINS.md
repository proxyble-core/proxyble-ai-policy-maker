Input Plugins
=============

Input plugins are loaded at run-time in order to obtain the data stream. When declaring a new stream using the CREATE STREAM command, you must specify the input plugin used.\
Additional plugins may be developed as needed.

# Included with RioDB

The following Input Plugins are available when you install RioDB:  
    bench: A number generator for testing.  
    http: Opens a port listening for HTTP requests.  
    stdin: Text typed in the console session where RioDB executable is running.  
    tcp: Opens a port listening for TCP requests.  
    udp: Opens a port listening for UDP datagrams.  

> Note: The INPUT, after parsing, must contain the fields declared in the stream.

# Input Plugins used for Proxyble

In the Proxyble solution, we only need 2 input plugins in RioDB: UDP and LOCAL. 

## UDP input plugin

The UDP input plugin opens a port for listening to UDP datagrams, without sending any response back.\
Each request can contain one single record or a batch of records. If a request can contain a batch of records, then it will be up to the PARSER plugin to separate records from the same batch.

> Note, the user executing RioDB must have firewall permissions in the operating system to open a network port.

### Parameters

port: REQUIRED, The port number to be opened. The value must be a positive integer and not conflict with any other ports in use. When starting multiple streams, make sure they each use a different port number.

buffer_size: OPTIONAL, the size (in bytes) of the buffer for allocating incoming requests. The value must be a positive integer. If not provided, the default value is 1024.

queue_capacity: OPTIONAL, sets a backlog limit in case the INPUT stream is receiving data faster than RioDB can process. This is to avoid the JVM running out of memory. So you can set a max value that will comfortably fit in your JVM space. Value must be a positive integer. If not specified, the default value used is 1000000, and represents the number of queued requests (not the number of bytes).

### Syntax

```
INPUT UDP (
    port <int value>
    buffer_size <int value>
    queue_capacity <int value>
)
```

### Example

To start listening for UDP requests on port 9898:

```
INPUT udp (
    port 5244
)

```

## local input plugin

The 'LOCAL' input plugin is used when creating a stream in RioDB that receives data from the output queries of another stream. It's possible to chain streams so that Stream A has a query with output that sends data to Stream B, which has a query with output that sends data to Stream C. 

To do this, we create streams using the LOCAL input plugin.
A query with OUTPUT LOCAL sends data to a stream with INPUT LOCAL. 

For proxyble ecosystem, the incoming data will always be one single string, and will be used as one single string. So we don't need to parse it into a message object that has separate number and string fields. It's just one string field. 

```
create stream rule_queue (
        line string
)
INPUT local;
```
