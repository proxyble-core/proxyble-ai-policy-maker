Parser Plugins
==============

Parser plugins are used to parse incoming message text into fields and are optionally configured in the CREATE STREAM command.

# Included with RioDB

The following Parser Plugins are available when you install RioDB:\
    delimited: Parses data records that are delimited by a character, like comma-separated records.  
    fixed Width: Parses data records that have fields determined by substring length.  
    json: Parses data records that come in JSON Format.  
log: Parses a record such as a system log.  

> Note, that if a parser plugin is not specified in the CREATE STREAM command, the default setting is delimited by tab.

If a parser is missing an expected value, the entire message is discarded and is not processed through windows or queries. RioDB writes a warning to its log, then suppresses repeated warnings for a while so high-throughput malformed input does not create millions of log lines.


# Parsing access logs

There are 2 useful parsers. 


## 1. Delimited Parser

The DELIMITED parser plugin is used to take in a string and extract the fields when they are originally separated by a character. For example, taking in tab-delimited data and extracting each field.

### Parameters

delimiter: OPTIONAL, the character that separates each field. If not provided, RioDB uses "tab" as the default delimiter.

record_delimiter: OPTIONAL, the character that separates each record, in case the payload is a batch of multiple records. If not provided, the default record delimiter is a newline character. Note that in some operating systems, that is different from a carriage return character.

skip_fields: OPTIONAL, it ignores certain incoming fields. For example, let's say you stream providers records with 5 fields, but your RioDB stream only cares about 3, then you can instruct which 2 fields from the original record are not wanted and should be skipped.

### Syntax

```
PARSER delimited (
    delimiter <single char>
    record_delimiter <single char>
    skip_fields '<comma-separated integers>'
)
```

### Example

To parse records like "session_id,request_type,reresponse_time"

```
02938470293847,POST,0.32
20938472304872,GET,0.1
2-304870238470,POST,0.42
```

You can use

```
PARSER delimited (
    delimiter ','
)

```

* * * * *

If you don't care about the first two fields:

```
PARSER delimited (
    delimiter ','
    skip_fields '1,2'
)
```

* * * * *

To parse records that are tab-delimited, records terminated by newline, you don't need any properties, because it's the plugin's default settings:

```
PARSER delimited
```

## 2. log parser

The LOG parser plugin is used to take in a string and extract the fields when they originally resemble a system log line.

### Parameters

pattern: The pattern of the log line. The Apache access log, for example`* - * [*] "* *" * *`.

### Syntax

! and * are wildcards that represent a field to be extracted. The * is for wanted fields that map to a field in the RioDB stream, whereas ! is a wildcard for fields to be tossed (not used).

For example, consider this Apache access.log

`10.10.10.10 - Scott [23/Aug/2019:21:17:34 +0000] "GET /news/excitingstuff.html HTTP/1.1" 200 559654`

To extract the fields: ip_address, user, timestamp, method, message, response_code, response_size, we would use:\
`* - * [*] "* *" * *`

But if we only want the ip_address and the method, the pattern would use the '!' wildcard for the unwanted fields:\
`* - ! [!] "* !" ! !`

```
PARSER log (
    pattern '<your pattern string>'
)
```

### Example

To parse apache access log such as\
`10.10.10.10 - Scott [23/Aug/2019:21:17:34 +0000] "GET /news/excitingstuff.html HTTP/1.1" 200 559654`

```
CREATE STREAM apache_access_log (
    ip STRING,
    user STRING,
    date TIMESTAMP 'dd/MMM/yyyy:HH:mm:ss Z',
    method STRING,
    message STRING,
    response_code NUMBER,
    response_size NUMBER
)
INPUT UDP(
    port 2334
)
PARSER LOG (
    pattern '* - * [*] "* *" * *'
);
```

Use the '!' wildcard to ommit fields:

```
CREATE STREAM apache_access_log (
    ip STRING,
    date TIMESTAMP 'dd/MMM/yyyy:HH:mm:ss Z',
    method STRING,
    response_code NUMBER
)
INPUT UDP(
    port 2334
)
PARSER LOG (
    pattern '* - ! [*] "* !" * !'
);
```

## 3. JSON parser

The JSON parser plugin is used to take in a string and extract the fields when they are originally formatted as a JSON object.

### Parameters

fields: The keys in the JSON data, separated by commas. For example "session_id,request_type,response_ms".

accept_batch: OPTIONAL. If requests received may contain a batch of JSON records. NOTE that a batch of json records is NOT the same as a JSON array containing records inside a JSON array. These are independent records followed one by another in the same payload.\
This parameter does not require a value. If you pass the parameter, then it's taken as 'true'.

### Syntax

```
PARSER json (
    fields '<strings separated by comma>'
    accept_batch
)
```

### Example

To parse records like...

```
{
    "session_id": "79238746923874",
    "request_type" "GET",
    "response_ms", 0.23
}
```

You can use

```
PARSER json (
    fields 'session_id,request_type,response_ms'
)
```

If the payload can contain multiple JSON lines (as complete json objects one after the other separated by new line):

```
PARSER json (
    fields 'session_id,request_type,response_ms'
    accept_batch
)
```

For maximum performance, list the fields in the order that the keys are expected to appear in the received json payload. 