WPWatcher **must read a configuration file to send mail reports**. 

## Mail server settings

- Send email reports as
```ini
from_email=WordPressWatcher@inc.com
```
- Mail server and port
```ini
smtp_server=mailserver.inc.com:587
```
- Use authentication, default to No
```ini
smtp_auth=Yes
```
- Auth username
```ini
smtp_user=office@inc.com
```
- Auth password
```ini
smtp_pass=p@assw0rd
```
- Use SSL, default to No
```ini
smtp_ssl=Yes
```

If you use Gmail, make sure you set up gmail to work with "less secure apps" [here](https://myaccount.google.com/lesssecureapps?pli=1).  

## Reports settings

Setup mail server settings and turn on `send_email_report` in the config file or use `--send` if you want to receive reports.

- Whether to send emails for alerting of the WPScan result (ALERT or other).  
If missing, default to No
```ini
send_email_report=No
```
Overwrite with arguments: `--send`
- Whether to report warnings and track the warnings fixes.
Will send WARNING notifications and will include warnings in ALERT reports.  
If missing, default to Yes
```ini
send_warnings=Yes
```
- Wheter to include Informations in the reports. Send INFO notifications if no warnings or alerts are found.  
If missing, default to No
```ini
send_infos=No
```
Overwrite with arguments: `--infos`
- Send ERROR notifications if wpscan failed.  
If missing, default to No
```ini
send_errors=No
```
Overwrite with arguments: `--errors`
- Attach text output file with raw WPScan output when sending a report  
```ini
attach_wpscan_output=No
```
Overwrite with arguments: `--attach`
- Global email report recepients, will always receive email reports for all sites.  
Must be a valid Json string
```ini
email_to=["securityalerts@domain.com"]
```
Overwrite with arguments: `--email_to Email [Email...]`
- Minimum time inverval between sending two report with the same status.  Examples of valid strings: `8h`, `2d8h5m20s`, `2m4s`
If missing, default to `0s`
```ini
resend_emails_after=3d
```
Overwrite with arguments: `--resend Time string`
- Send any error email to those addresses and not to other recipients (`email_to` options).  
Applicable only if `send_errors=Yes`.  
Must be a valid Json string
```ini
email_errors_to=["admins@domain.com"]
```

## Reports statuses

One report is generated per site and the reports are sent individually when finished scanning a website.  
Email notification can have 5 status: 

**`ALERT`**: You have a vulnerable Wordpress, theme or plugin.  
**`WARNING`**: You have an outdated Wordpress, theme or plugin. Not necessarily vulnerable but more risky.   
**`FIXED`**: All issues are fixed or added to false positives.  
**`INFO`**: WPScan did not find any issues with your site.   
**`ERROR`**: WPScan failed.   

Tip: set `--format cli` in  `wpscan_args` config option or arguments to parse complete WPScan output. Alerts, Warnings and Infos might differ whether you're using cli or json format.

