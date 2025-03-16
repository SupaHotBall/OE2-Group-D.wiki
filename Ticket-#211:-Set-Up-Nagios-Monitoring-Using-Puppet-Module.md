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

Create the .pp files within the manifests directory

```
sudo mkdir /etc/puppetlabs/code/modules/nagios/manifests/config.pp
sudo mkdir /etc/puppetlabs/code/modules/nagios/manifests/init.pp
sudo mkdir /etc/puppetlabs/code/modules/nagios/manifests/install.pp
sudo mkdir /etc/puppetlabs/code/modules/nagios/manifests/service.pp
```

![image](https://github.com/user-attachments/assets/f9394bc7-8e48-4845-b66f-62da23b50152)

Configure the install class in the install.pp file

```
class nagios::install {
    package { "nagios4":
        ensure  => present,
        require => User["nagios"],
    }

   user { "nagios":
       ensure  => present,
       comment => "Nagios user",
       gid     => "nagios",
       shell   => "/bin/false",
       require => Group["nagios"],
     }

   group { "nagios":
       ensure => present,
    }
}
```

![image](https://github.com/user-attachments/assets/bf4c7d59-d55f-4a38-8846-029a850b469e)

Ensure that the nagios class is created in the init.pp file

```
class nagios {
  include nagios::install
}
```

![image](https://github.com/user-attachments/assets/2a5f4f14-a761-466f-a5ff-d4eb4f6aa782)

Test that the configuration has applied to the server

```
sudo puppet agent --test
sudo systemctl status nagios4.service
```

![image](https://github.com/user-attachments/assets/a2ae795e-a519-4c49-b231-5e716031c239)

Configure the service.pp file next

![image](https://github.com/user-attachments/assets/1b992fca-d587-4b25-8ba3-0deb16ef6d29)


***

### Challenges

```
Error: Systemd start for nagios failed!
journalctl log for nagios:
-- No entries --

Error: /Stage[main]/Nagios::Service/Service[nagios]/ensure: change from 'stopped                                                                                                                                                                                               ' to 'running' failed: Systemd start for nagios failed!
journalctl log for nagios:
-- No entries --
```
![image](https://github.com/user-attachments/assets/787f83e6-6f86-46c9-af0a-31af866234c7)


The above error was encountered while trying to apply the service.pp configuration to the server with puppet agent test. The reason for this error was because the service name in the file was named incorrectly as "nagios" instead of "nagios4" which is the correct name of the service. Once this was changed, the configuration applied successfully.

![image](https://github.com/user-attachments/assets/9dc9a8ce-687e-4474-b239-77beb9e07cc1)


***

### External Resources

***

### Ticket Reference 

***