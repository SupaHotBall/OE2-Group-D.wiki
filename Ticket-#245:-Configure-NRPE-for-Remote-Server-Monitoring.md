### Task 

NRPE Server Setup
* Install nagios-nrpe-server on target servers (app/db/backup)
* Configure allowed_hosts in nrpe.cfg to permit mgmt server
* Define custom check commands (e.g., disk space monitoring)

Nagios Server Configuration
* Install nagios-nrpe-plugin on mgmt server
* Create "Remote Checks" hostgroup in Nagios
* Configure NRPE service checks in Puppet

Puppet Automation
* Develop NRPE configuration module
* Apply module to app/db/backup servers
* Exclude mgmt server from NRPE configuration

***

### Steps Taken

***

### Challenges

***

### External Resources

***

### Ticket Reference 

***