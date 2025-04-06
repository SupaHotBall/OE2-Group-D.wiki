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
sudo nano /etc/puppetlabs/code/modules/nagios/manifests/config.pp
sudo nano /etc/puppetlabs/code/modules/nagios/manifests/init.pp
sudo nano /etc/puppetlabs/code/modules/nagios/manifests/install.pp
sudo nano /etc/puppetlabs/code/modules/nagios/manifests/service.pp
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

Configure the service.pp file next

![image](https://github.com/user-attachments/assets/1b992fca-d587-4b25-8ba3-0deb16ef6d29)

Test that the configuration has applied to the server

```
sudo puppet agent --test
sudo systemctl status nagios4.service
```

![image](https://github.com/user-attachments/assets/a2ae795e-a519-4c49-b231-5e716031c239)

Ensure that the service class is included in the init.pp file.

Create the htpasswd.users file and add nagiosadmin as the user

`sudo htpasswd -c /etc/puppetlabs/code/environments/production/modules/nagios/files/htpasswd.users nagiosadmin`

![image](https://github.com/user-attachments/assets/92100d1e-16fa-47c2-816c-c966c2cdc6e2)

Configure the config.pp file

```
class nagios::config {
    file { "/etc/nagios4/nagios.cfg":
        ensure  => present,
        source  => "puppet:///modules/nagios/nagios.cfg",
        mode    => "0444",
        owner   => "root",
        group   => "root",
        require => Class["nagios::install"],
        notify  => Class["nagios::service"],
    }

    file { "/etc/nagios4/htpasswd.users":
        ensure  => present,
        source  => "puppet:///modules/nagios/htpasswd.users",
        mode    => "0644",
        owner   => "root",
        group   => "root",
        require => Class["nagios::install"],
        notify  => Class["nagios::service"],
    }

    file { "/etc/nagios4/conf.d":
        ensure  => directory,
        mode    => "0775",
        owner   => "root",
        group   => "puppet",
        require => Class["nagios::install"],
    }

    nagios_host { "db-x.oe2.org.nz":
        target               => "/etc/nagios4/conf.d/ppt_hosts.cfg",
        alias                => "db",
        check_period         => "24x7",
        max_check_attempts   => 3,
        check_command        => "check-host-alive",
        notification_interval => 30,
        notification_period  => "24x7",
        notification_options => "d,u,r",
        mode                 => "0444",
    }
}



```

![image](https://github.com/user-attachments/assets/79c6a277-7c84-4bc5-b8a8-405141ccf658)

Apply the module

`sudo puppet agent --test`

![image](https://github.com/user-attachments/assets/b386aa48-2575-4cfd-9564-5a729b0c538b)

Install the puppet nagios plugin on the puppet master

`puppet module install puppetlabs-nagios core`

![image](https://github.com/user-attachments/assets/094e3818-02b3-4d43-8af8-14e387501198)

Check Apache configuration. Open the Nagios Apache config file at /etc/apache2/conf-enabled/nagios4-cgi.conf
Edit the configuration to allow all ips

![image](https://github.com/user-attachments/assets/83f9c8a4-1c1d-4ffe-a76f-ed1bc7b02b69)
 
Restart apache2.service and nagios4.service to ensure that the changes are applied

![image](https://github.com/user-attachments/assets/621e1a1d-216b-4248-a450-57521eeb7d74)

Check that the web interface for Nagios is accessible

![image](https://github.com/user-attachments/assets/b50296c5-7771-4226-b64b-0233ef3dd27f)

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

To fix the issue of cgi files being downloaded instead of executed, enable the cgi module.

`a2endmod cgi`

Restart apache2 after

`systemctl restart apache2`

Language validation error in the init.pp file 

![image](https://github.com/user-attachments/assets/7b8bda51-b8f7-4f07-9aea-1347866dd241)

This error was caused by a typo within the init.pp file. It was resolved and the configuration applied successfully after correcting the language

![image](https://github.com/user-attachments/assets/80bb782c-80b3-4b81-aa06-5f253268e1bc)

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=211

***