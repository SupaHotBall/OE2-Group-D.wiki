### Task 

**Create Puppet Module:**
* Use a Puppet module to install Nagios on the designated server.
* Ensure all dependencies are resolved during installation.
* Apply the Puppet manifest to automate Nagios setup and configuration.
* Verify that Nagios is running and monitoring systems as expected

**Configure Nagios:**
* Set up Nagios to monitor the database server.
* Use Puppet to manage Nagios configuration files .

**Documentation:**
* Document the Puppet module structure, parameters, and usage.
* Include troubleshooting steps and solutions if any issues arise.

**Validation:**
* Test Nagios monitoring functionality.
* Ensure alerts and notifications are working correctly.

***

### Steps Taken

Create the directory for the nagios module in the puppet modules directory

`sudo mkdir /etc/puppetlabs/code/modules/nagios`

![image](https://github.com/user-attachments/assets/3b6a084e-0ebd-4c2c-86ac-f444dcd6a125)

Inside the nagios module directory; create the manifests, files and templates directories

```
sudo mkdir /etc/puppetlabs/code/modules/nagios/manifests
sudo mkdir /etc/puppetlabs/code/modules/nagios/files
sudo mkdir /etc/puppetlabs/code/modules/nagios/templates
```
![image](https://github.com/user-attachments/assets/feb019c5-66b0-4ccf-88fb-311f29aff9fd)


***

### Challenges

***

### External Resources

***

### Ticket Reference 

***