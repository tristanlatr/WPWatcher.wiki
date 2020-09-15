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

One syslog message is sent per scanned website.  

The syslog `message` field contains a string formatted like: 

    WPScan result summary: alerts=2, warnings=6, infos=13, error=0

Additionally, WPWatcher leverage the RFC5424 `structured_data` field to pass the WPScan report results.  

The following attributes should be parsed out of the box by the Syslog server:  
- `site`: URL of the website
- `status`: Report status: `ALERT`, `WARNING`, `INFO` or `ERROR`
- `datetime`: Scan started date time
- `alerts`: List of alerts
- `warnings`: List of warnings
- `infos`: List of infos
- `fixed`: List of fixed items
- `error`: Error string
- `last_email`: Last email sent date time
- `summary`: Dictionary with a `table` element representing all components like in emails
