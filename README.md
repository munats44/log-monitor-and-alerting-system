# log-monitor-and-alerting-system
This project will be a python tool that reads system authentication logs, detects preset security events, and generates alerts. 
Objectives
Automate the review of authentication logs, which is slow and error-prone to do by hand.
Detect common signs of attack, such as brute-force attempts and unexpected root access.
Produce a short report that puts the most serious alerts first, so they can be handled quickly.
Support the DevSecOps idea of automated, repeatable security checks that can run in a pipeline.
Features
Log parsing: turns raw syslog-style lines into structured events (time, service, message) using a regular expression.
Detection rules:
Event	Severity
Brute force: 5 or more failed logins from one IP	HIGH
Successful root login over SSH	HIGH
Failed login attempt as root	MEDIUM
Failed attempt to switch to root with su	MEDIUM
New user account created (useradd)	MEDIUM
Failed login for any other user	LOW

Setup and Usage
# 1. Clone the repository
git clone <YOUR-REPOSITORY-URL>
cd <repository-folder>

# 2. Run against the included sample log
python3 auth_monitor.py sample_auth.log

# 3. Or run against your own log file
python3 auth_monitor.py /path/to/auth.log

How It Works
Parse: each log line is matched against a regex that extracts the timestamp, service name, and message.
Detect: each message is checked against the rules above. Failed logins are also counted per IP address.
Report: IPs at or above the brute-force threshold generate a HIGH alert, alerts are sorted by severity, and the report is written to disk.

Limitations and Future Work
Only recognizes OpenSSH, su, and useradd message formats; other log formats need new rules.
Brute-force detection counts failures across the whole log and does not use a time window.
Log lines without a year can't be sorted chronologically across years.
Ideas: add a time window, email or Slack alerts, JSON output, and running it automatically in a CI/CD pipeline or on a schedule.
