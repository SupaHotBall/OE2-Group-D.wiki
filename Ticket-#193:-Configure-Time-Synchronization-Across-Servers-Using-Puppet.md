### Task 

* Create Puppet Manifest:
* Develop a Puppet manifest to configure time synchronization on all servers.
* Use the appropriate Puppet module to manage time settings.

* Apply Configuration:
* Apply the Puppet manifest to all servers.
* Ensure the time synchronization service is running and configured correctly.

***

### Steps Taken

Create the Puppet module structure for the ntp service module (/etc/puppetlabs/code/modules/ntp_service) on the management server.

![image](https://github.com/user-attachments/assets/9df2c936-8773-4a8e-bc06-974d97e5e8f0)

```
sudo mkdir ntp_service
sudo mkdir ntp_service/manifests
sudo mkdir ntp_service/files
sudo mkdir ntp_service/templates
```

Create the init.pp file in the manifests subdirectory

`sudo nano init.pp`

![image](https://github.com/user-attachments/assets/557cf207-23fe-4fb0-838a-86a2a9b8278a)

Edit the init.pp file with the code for managing NTP

![image](https://github.com/user-attachments/assets/0bac1a3b-0d25-4bd7-bf99-7ac2d46b55b6)

Retrieve the template file and place it in the templates directory

![image](https://github.com/user-attachments/assets/305b7006-ba72-4332-8bd6-1e286173025c)

Apply the module to all puppet nodes in the site.pp file located at /etc/puppetlabs/code/environments/production/manifests/

`include ntp_service`

![image](https://github.com/user-attachments/assets/2c5b1273-9a89-45b7-97fa-b2ec506cacfe)

**Repeat steps below for all servers - db, apps and backup**

Run the puppet agent on each machine to apply the configuration

`sudo puppet agent --server=mgmt-d --no-daemonize --verbose --onetime`

![image](https://github.com/user-attachments/assets/d7f14408-3b44-463e-a706-d32eb6de5af7)

Verify that the ntp service is running

`sudo systemctl status ntp`

![image](https://github.com/user-attachments/assets/c738746a-1675-45aa-90df-7131ab1cf04c)

Check for ntp synchronization

`ntpq -p`

![image](https://github.com/user-attachments/assets/025db0dd-5393-4f61-81ba-c360f63106f9)

Check the time accuracy between the agents and the master are consistent within milliseconds.

`date`

mgmt-d server:

![image](https://github.com/user-attachments/assets/f60b4cad-cd75-48a3-b4e1-8c7db37abefb)

db-d server:

![image](https://github.com/user-attachments/assets/5872073d-a0b8-4e00-96d3-ad3659bc5e7c)

Check NTP for logs if there are any errors

`sudo tail -f /var/log/syslog | grep ntp`

***

### Challenges

N/A

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=193

***