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

Fix Attempt 1: Ensure correct ownership of file system permissions

`sudo chown -R mysql:mysql /var/lib/mysql`

And then check with `sudo ls -ld /var/lib/mysql`

The file system has the correct permissions so we can `sudo systemctl restart mariadb` and check if it runs

Nothing changes and the restart of mariadb still fails with the error:

```
[group-d@Db ~]$ sudo systemctl restart mariadb
Job for mariadb.service failed because the control process exited with error code.
See "systemctl status mariadb.service" and "journalctl -xeu mariadb.service" for details.
```

We check `sudo journalctl -xeu mariadb.service` for more details

```
[group-d@Db ~]$ sudo journalctl -xeu mariadb.service
Journal file /var/log/journal/8f502ed8541244db8ceb559eef1d08d6/user-1002.journal is truncated, ignoring file.
░░ Subject: A start job for unit mariadb.service has begun execution
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ A start job for unit mariadb.service has begun execution.
░░
░░ The job identifier is 1415454.
May 25 20:18:02 db-d systemd[1]: mariadb.service: Main process exited, code=exited, status=1/FAILURE
░░ Subject: Unit process exited
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ An ExecStart= process belonging to unit mariadb.service has exited.
░░
░░ The process' exit code is 'exited' and its exit status is 1.
May 25 20:18:02 db-d systemd[1]: mariadb.service: Failed with result 'exit-code'.
░░ Subject: Unit failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ The unit mariadb.service has entered the 'failed' state with result 'exit-code'.
May 25 20:18:02 db-d systemd[1]: Failed to start MariaDB 10.6.21 database server.
░░ Subject: A start job for unit mariadb.service has failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ A start job for unit mariadb.service has finished with a failure.
░░
░░ The job identifier is 1415454 and the job result is failed.
[group-d@Db ~]$ sudo ls -ld /var/lib/mysql
drwxr-xr-x 6 mysql mysql 4096 May 25 20:18 /var/lib/mysql
[group-d@Db ~]$ mount | grep '/var/lib/mysql'
[group-d@Db ~]$ sudo systemctl restart mariadb
Job for mariadb.service failed because the control process exited with error code.
See "systemctl status mariadb.service" and "journalctl -xeu mariadb.service" for details.
```

This doesn't identify a specific problem but returns generic errors which aren't very helpful. However while checking how much free space the disk has a problem can be observed on the db-server. 

```
[group-d@Db ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        29G   29G     0 100% /
tmpfs           2.0G     0  2.0G   0% /dev/shm
tmpfs           783M   78M  705M  10% /run
tmpfs           5.0M     0  5.0M   0% /run/lock
efivarfs        128M  9.8K  128M   1% /sys/firmware/efi/efivars
/dev/sda15      105M  6.1M   99M   6% /boot/efi
/dev/sdb1       7.8G   28K  7.4G   1% /mnt
tmpfs           392M  4.0K  392M   1% /run/user/1001
[group-d@Db ~]$ df -i
Filesystem      Inodes  IUsed   IFree IUse% Mounted on
/dev/root      3870720 123935 3746785    4% /
tmpfs           500738      1  500737    1% /dev/shm
tmpfs           819200    758  818442    1% /run
tmpfs           500738      3  500735    1% /run/lock
efivarfs             0      0       0     - /sys/firmware/efi/efivars
/dev/sda15           0      0       0     - /boot/efi
/dev/sdb1       524288     12  524276    1% /mnt
tmpfs           100147     26  100121    1% /run/user/1001
[group-d@Db ~]$ sudo mysqld --user=mysql
[group-d@Db ~]$
```

This shows that the space on /dev/root is being 100% used, which could be a reason for why the mariadb service is failing to start. The same problem can be observed on the apps-d server

![image](https://github.com/user-attachments/assets/b8be314d-710b-4ee1-88ce-61a01fa7f471)

Upon further investigation, a malicious script was found in the /usr/local/bin/tmp/ directory which was running code which would fill up the disk space until it was full. This script was also found in the db-d server

![image](https://github.com/user-attachments/assets/1c51f0bb-8f13-42a6-9252-dc01f8a588be)

In order to resolve this issue, the diskbomb directory which the script creates was removed with `sudo rm -r diskbomb` and the simdiskattack.service was disabled. After the fixes, disk space went from 100% used back down to 15%

![image](https://github.com/user-attachments/assets/e00dcc29-9641-4460-932d-836c98fe8b37)

![image](https://github.com/user-attachments/assets/72d019d8-c15f-43b3-8acd-72e05edbf84b)

The same process was followed to free up the disk space on db-d

```
[group-d@Db ~]$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        29G  3.9G   26G  14% /
```

The services were then restarted. Apache2 on apps-d and MariaDB on db-d. Apache2 server remained active and up while MariaDB remained active for less than minute before failing again. 


Before Fix (Apache): 

![image](https://github.com/user-attachments/assets/de6db3c2-6067-419d-9cc2-914cbae3736d)

After Fix (Apache):

![image](https://github.com/user-attachments/assets/15cfdd80-1a93-44df-8dad-087c783ba4b4)

Before Fix (MariaDB):



### Challenges

***

### External Resources

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=343

***