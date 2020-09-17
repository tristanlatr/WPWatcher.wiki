#### Install syslog library  

Syslog feature uses `Rfc5424SysLogHandler` from [rfc5424logging](https://github.com/jobec/rfc5424-logging-handler).

Make sure the Python package `rfc5424-logging-handler` is installed.  

#### Configure

Configuration:

```ini
# Syslog settings

# Your syslog server
syslog_server=syslogserver.ca
syslog_port=514

# TCP or UDP: 
# `SOCK_STREAM` to use TCP stream 
# `SOCK_DGRAM` to send UDP packets (not recommended)  
syslog_stream=SOCK_STREAM 

# Additionnal settings, must be valid JSON
syslog_kwargs={"enterprise_id":42, "msg_as_utf8":true, "utc_timestamp":true}
```

Additional parameters can be passed during `Rfc5424SysLogHandler` initiation with the `syslog_kwargs` configuration options.  
See https://rfc5424-logging-handler.readthedocs.io/en/latest/basics.html#usage for more infos on init arguments.  

Multiple CEF syslog messages are sent per scanned website.  
