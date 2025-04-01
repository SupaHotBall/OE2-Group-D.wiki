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

Create a Puppet module for NRPE. We will start by creating a new directory in modules 

`sudo mkdir /etc/puppetlabs/code/modules/nagios_nrpe`

![image](https://github.com/user-attachments/assets/61eacac6-0743-4385-b59d-440c420edb60)

Inside the nagios_nrpe module directory, create the manifests, files and templates directories

```
sudo mkdir /etc/puppetlabs/code/modules/nagios_nrpe/manifests
sudo mkdir /etc/puppetlabs/code/modules/nagios_nrpe/files
sudo mkdir /etc/puppetlabs/code/modules/nagios_nrpe/templates
```

![image](https://github.com/user-attachments/assets/02b2e730-dd11-4416-9e36-1125fbd528fa)


***

### Challenges

***

### External Resources

***

### Ticket Reference 

***