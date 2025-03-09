### Task 

* Create Puppet Manifest:
* Develop a Puppet manifest to configure time synchronization on all servers.
* Use the appropriate Puppet module to manage time settings.

* Apply Configuration:
* Apply the Puppet manifest to all servers.
* Ensure the time synchronization service is running and configured correctly.

***

### Steps Taken

Create the Puppet module structure (etc/puppetlabs/code/modules) on the management server.

![image](https://github.com/user-attachments/assets/9df2c936-8773-4a8e-bc06-974d97e5e8f0)

```
sudo mkdir ntp_service
sudo mkdir ntp_service/manifests
sudo mkdir ntp_service/files
sudo mkdir ntp_service/templates
```

Create the init.pp file in the manifests subdirectory.

![image](https://github.com/user-attachments/assets/557cf207-23fe-4fb0-838a-86a2a9b8278a)


***

### Challenges

***

### External Resources

***

### Ticket Reference 

***