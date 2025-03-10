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





***

### Challenges

***

### External Resources

***

### Ticket Reference 

***