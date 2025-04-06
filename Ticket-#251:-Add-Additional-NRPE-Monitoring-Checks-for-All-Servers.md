### Task 

Extend the NRPE setup to include additional health and performance checks across all monitored servers: db-d, apps-d, and backup-d.
The goal is to ensure full visibility of each server’s state via Nagios by adding and verifying a wider range of NRPE checks.

Success Criteria:

* All 3 servers are reporting the following via NRPE to Nagios:
* Disk space (check_sdb1)
* Logged-in users (check_users)
* Load average (check_load)
* Swap usage (check_swap)
* Total processes (check_procs)
* Zombie processes (check_zombie_procs)
* Any critical or warning thresholds are correctly flagged in the Nagios UI.
* All NRPE config and service definitions are consistently managed using Puppet.

***

### Steps Taken

***

### Challenges

***

### External Resources

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=251

***