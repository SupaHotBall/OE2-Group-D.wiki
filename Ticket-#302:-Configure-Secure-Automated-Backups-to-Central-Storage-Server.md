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

Access the offsite backup server at 20.40.64.18 and change the credentials

![image](https://github.com/user-attachments/assets/39c6c87e-19f8-409b-a166-65f1d8eb1cbd)

Change the password 
`passwd`

![image](https://github.com/user-attachments/assets/5c7cd0b8-78c6-423c-9ea4-c85d75e8dc89)

Create the directory structure
`mkdir -p ~/mgmt ~/app ~/db ~/backup`

![image](https://github.com/user-attachments/assets/169d58dd-8af7-4ffd-bfbf-dc3c720da442)

Generate an SSH keypair for each source server (mgmt, apps etc.)

`ssh-keygen -t rsa -b 4096 -C "backup@group-d"` 

Save the keys in the default locations and leave the passphrase empty by hitting enter

![image](https://github.com/user-attachments/assets/cb7d97eb-1c39-40dc-b0e7-5b3c589a8810)

Add the public key to the authorized keys on the offsite backup server

`cat ~/.ssh/id_rsa.pub | ssh group-d@20.40.64.18 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`

![image](https://github.com/user-attachments/assets/3ba65cd6-1c62-442d-9b75-dfffde83ce3f)

SSH into the offsite backup server from each source server to verify they can connect passwordless to the offsite backup server

`ssh group-d@20.40.64.18`

![image](https://github.com/user-attachments/assets/c59e5ee1-bb1e-4700-8276-6db78aee2544)



***

### Challenges

***

### External Resources

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=302

***