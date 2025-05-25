### Task 

One of our Operations team members reported a possible security attack on a subset of servers, as some critical services went down unexpectedly.
Please investigate the situation, identify the cause, and resolve all related issues.
Ensure the incident and resolution are documented thoroughly, including:

* ✅ Any commands, tools, or scripts used for detection and/or resolution
* ✅ Steps to mitigate current issues and prevent future reoccurrence
* ✅ Communication trail with stakeholders

Documentation should follow the standard incident response format as detailed below.
- Trigger/Root Cause(s):
Describe the underlying cause of the issue (e.g., malicious IP activity, vulnerability exploit, resource exhaustion, misconfiguration).

- Impact:
List impacted systems/services and how operations/users were affected.

- Detection:
Describe how the issue was identified (e.g., monitoring alerts, manual reports, log analysis).

- Resolution Steps:
Provide a step-by-step description of actions taken to contain, investigate, and resolve the issue.

- Correspondence with Affected Parties:
Include communication with the reporting Operations team member and the manager
- Before and After Evidence:
Screenshots, logs, or command outputs showing system state before and after remediation.

***

### Steps Taken

Identify the issue. From nagios ui we can see that the db-server is down, indicating a connectivity issue with MariaDB. In order to investigate this, we should log into the db server and run `sudo systemctl status mariadb` and `sudo journalctl -u mariadb.service --since "4 hours ago" | grep -Ei "failed|error"` to check the logs

![image](https://github.com/user-attachments/assets/331b35db-b5f1-488e-9769-ec7774b8de8b)

```
[group-d@Db ~]$ sudo systemctl status mysql
[sudo] password for group-d:
Sorry, try again.
[sudo] password for group-d:
× mariadb.service - MariaDB 10.6.21 database server
     Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Sun 2025-05-25 16:28:57 UTC; 3h 47min ago
       Docs: man:mariadbd(8)
             https://mariadb.com/kb/en/library/systemd/
    Process: 1514288 ExecStartPre=/usr/bin/install -m 755 -o mysql -g root -d /var/run/mysqld (code=exited, status=0/SU>
    Process: 1514289 ExecStartPre=/bin/sh -c systemctl unset-environment _WSREP_START_POSITION (code=exited, status=0/S>
    Process: 1514291 ExecStartPre=/bin/sh -c [ ! -e /usr/bin/galera_recovery ] && VAR= ||   VAR=/usr/bin/galera_recove>
    Process: 1514368 ExecStart=/usr/sbin/mariadbd $MYSQLD_OPTS $_WSREP_NEW_CLUSTER $_WSREP_START_POSITION (code=exited,>
   Main PID: 1514368 (code=exited, status=1/FAILURE)
     Status: "MariaDB server is down"
        CPU: 115ms

May 25 16:28:56 db-d systemd[1]: Starting MariaDB 10.6.21 database server...
May 25 16:28:57 db-d mariadbd[1514368]: 2025-05-25 16:28:57 0 [Warning] Can't create test file '/var/lib/mysql/db-d.low>
May 25 16:28:57 db-d mariadbd[1514368]: [92B blob data]
May 25 16:28:57 db-d mariadbd[1514368]: 2025-05-25 16:28:57 0 [ERROR] Aborting
May 25 16:28:57 db-d systemd[1]: mariadb.service: Main process exited, code=exited, status=1/FAILURE
May 25 16:28:57 db-d systemd[1]: mariadb.service: Failed with result 'exit-code'.
May 25 16:28:57 db-d systemd[1]: Failed to start MariaDB 10.6.21 database server.
lines 1-20/20 (END)
```
![image](https://github.com/user-attachments/assets/cd9c2c5c-f078-4b65-b8bb-462e0d9be275)

We can see from the logs that it is failing to start the mariadb service due to a file permission error 

```
[Warning] Can't create test file '/var/lib/mysql/db-d.lower-test'
[ERROR] Aborting
```

Fix 1: Ensure correct ownership of sudo chown -R mysql:mysql /var/lib/mysql


***

### Challenges

***

### External Resources

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=343

***