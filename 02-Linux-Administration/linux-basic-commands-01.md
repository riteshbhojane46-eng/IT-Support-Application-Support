Linux Basic Commands – 01

Objective

This document covers essential Linux commands used in IT Support, Linux Administration, and Application Support.

1. Directory Management

Command| Description
"pwd"| Display current working directory
"ls"| List files and directories
"cd"| Change directory
"mkdir"| Create a directory
"rmdir"| Remove an empty directory

2. File Management

Command| Description
"touch"| Create an empty file
"cat"| Display file contents
"cp"| Copy files
"mv"| Move or rename files
"rm"| Remove files

3. User and System Information

Command| Description
"whoami"| Display current logged-in user
"uname -a"| Display Linux system information

4. System Resource Monitoring

Command| Description
"df -h"| Check disk space utilization
"free -h"| Check RAM and swap memory usage
"top"| Monitor running processes and resource usage
"ps aux"| Display running processes

5. Network Troubleshooting

Command| Description
"ip addr"| Display network interfaces and IP addresses
"ping google.com"| Test network connectivity

6. Service Management and Log Analysis

Command| Description
"systemctl status cron"| Check cron service status
"journalctl -xe"| Inspect recent system journal logs

7. Practical Applications in IT Support

1. Use "pwd" and "ls" to navigate and inspect directories.
2. Use "mkdir" and "touch" to create directories and files.
3. Use "df -h" to investigate low disk space issues.
4. Use "free -h" to investigate memory utilization.
5. Use "top" and "ps aux" to investigate high CPU usage.
6. Use "ip addr" and "ping" to troubleshoot network connectivity.
7. Use "systemctl status" to investigate service failures.
8. Use "journalctl -xe" to investigate system errors.

8. Important Notes

- Be careful when using "rm" because deleted files may not be recoverable.
- "rmdir" removes only empty directories.
- "systemctl status" requires a service name, such as "systemctl status cron".
- "ping" checks connectivity but does not guarantee that every application or website is working.

Learning Outcome

After studying these commands, a beginner should understand basic Linux navigation, file management, user information, system monitoring, network troubleshooting, service management, and log analysis.

Category: Linux Administration
Level: Beginner
Project: Application Support Lab