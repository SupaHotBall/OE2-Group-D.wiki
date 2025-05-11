### Task 

- Initial Server Setup
* Access the offsite backup server at 20.40.64.18 using group credentials
* Change default password (p@ssword@oe2) immediately
* Create organized directory structure (e.g., /home/group-x/{mgmt,app,db,backup})


- Secure Authentication
* Generate SSH key pairs on each source server
* Deploy public keys to offsite backup server's authorized_keys
* Verify passwordless SSH connectivity

- Backup Script Development
* Create custom rsync scripts for each server type:
* rsync -avz -e "ssh -i /etc/backup/.ssh/id_rsa" /path/to/data/ group-x@20.40.64.18:/home/group-x/[server-type]/
- Include:
* Nagios/Puppet custom configurations
* ownCloud data and metadata
* MySQL database dumps (more on this in the next lab)
* Critical system configs and data

- Automation & Monitoring
* Implement Puppet module to:
* Distribute backup scripts
* Manage SSH keys
* Configure cron jobs (4x daily staggered schedule)
* Set up log rotation for backup operations
- Validation
* Test backup integrity checks
* Verify restore procedures
* Document backup/restore workflows

- Acceptance Criteria:
* ✔ Complete backup matrix documenting all protected assets ( If you have not already done it)
* ✔ Successful passwordless authentication to offsite backup server
* ✔ Rsync jobs running 4x daily via cron
* ✔ Puppet module managing all backup configurations
* ✔ Verified data recovery from backups
* ✔ Documentation covering:
* ✔ Backup schedule
* ✔ Data locations
* ✔ Restore procedures
* ✔ Key management

- Security Requirements:
* ✔ SSH key authentication only (password auth disabled)
* ✔ Private keys stored with 600 permissions
* ✔ Backup server access restricted to VPN
* ✔ All credentials rotated from defaults

***

### Steps Taken

***

### Challenges

***

### External Resources

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=302

***