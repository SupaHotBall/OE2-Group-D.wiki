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

Create the .pp files in the manifests directory

```
sudo nano /etc/puppetlabs/code/modules/nagios_nrpe/manifests/config.pp
sudo nano /etc/puppetlabs/code/modules/nagios_nrpe/manifests/init.pp
sudo nano /etc/puppetlabs/code/modules/nagios_nrpe/manifests/install.pp
sudo nano /etc/puppetlabs/code/modules/nagios_nrpe/manifests/service.pp
```

![image](https://github.com/user-attachments/assets/a3f0dfac-29bf-463b-bf49-c13d07e5e092)

Configure the install class for install.pp. We don't need to create a nagios user and group here because we already did it in the nagios module. Only the required installation packages are needed here

```
class nagios_nrpe::install {
    package { "nagios-nrpe-server":
        ensure  => present,
        require => User["nagios"],
    }
    package { "nagios-nrpe-plugin":
        ensure  => present,
        require => User["nagios"],
    }

}
```

![image](https://github.com/user-attachments/assets/23ab3599-9987-40be-a767-7d0f1da2b696)

Include the nagios_nrpe::install class within the init.pp file

```
class nagios {
  include nagios_nrpe::install
}
```

![image](https://github.com/user-attachments/assets/106d6bb3-2c7d-49c6-9575-1b33bbd8d018)

Configure the service.pp file

```
class nagios_nrpe::service {
  service { 'nagios-nrpe-server':
    ensure     => running,
    hasstatus  => true,
    hasrestart => true,
    enable     => true,
    require    => Class['nagiosnrpe::install'],
  }
}
```

![image](https://github.com/user-attachments/assets/5e295d0a-160e-447b-b9b2-e04e27900ecb)

Include the service class in the init.pp file

`include nagios_nrpe::service`

![image](https://github.com/user-attachments/assets/c9f2d672-fa5c-4c2b-adfc-02c9c53dbad5)

Ensure that the puppet module is applied first so that the nrpe server package is installed on the management server

`sudo puppet agent --test`

Once the package is installed, navigate to the location of the NRPE service configuration file which should be located at /etc/nagios/nrpe.cfg

Copy this file into the files directory in the nagios_nrpe module

'sudo cp /etc/nagios/nrpe.cfg /etc/puppetlabs/code/modules/nagios_nrpe/files/nrpe.cfg'

**It's important to note that the config file which should be edited is the copy, not the original version**

Configure the NRPE server to perform a disk check. Run `df` to see which device is currently mounted on the system. 

![image](https://github.com/user-attachments/assets/bc56f9c2-e4f3-4475-98a4-bdf8495ce2d0)

In this scenario, the mounted device is sdb1 so we need the line in the config file command[check_hda1]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/hda1 needs to be changed to:

`command[check_sdb1]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/sdb1`

![image](https://github.com/user-attachments/assets/568bbba5-74b6-4358-875c-51e7034d1525)

Edit the config.pp file with the correct configuration for the nrpe server

```
class nagios_nrpe::config {
  file { "/etc/nagios/nrpe.cfg":
    ensure  => present,
    source  => "puppet:///modules/nagios_nrpe/nrpe.cfg",
    mode    => "0444",
    owner   => "root",
    group   => "root",
    require => Class["nagios_nrpe::install"],
    notify  => Class["nagios_nrpe::service"],
  }
}

```

![image](https://github.com/user-attachments/assets/c313eb80-77a8-4d61-9ea8-2d4815747661)


After this is done, restart the nagios-nrpe-server so that the changes will take effect and check that the server is running

```
sudo systemctl restart nagios-nrpe-server
sudo systemctl status nagios-nrpe-server
```

![image](https://github.com/user-attachments/assets/786ea0e1-6eeb-41b1-b74e-b81e49b16380)

Ensure that the init.pp file includes all the classes

```
class nagios_nrpe {
  include nagios_nrpe::install
  include nagios_nrpe::config
  include nagios_nrpe::service
}

```

![image](https://github.com/user-attachments/assets/18673a36-3f89-4a69-b86c-0c43021aec1f)

Run `sudo puppet agent --test` to apply the new configurations

![image](https://github.com/user-attachments/assets/2cc237dd-d9ea-46eb-a151-855aec633adc)

Install the plugin package to allow nagios to remote check other servers with NRPE

`sudo apt install nagios-nrpe-plugin`

![image](https://github.com/user-attachments/assets/1e683df3-7c63-49f9-836a-550d6cc2a8d1)

Add a new hostgroup and service to the nagios config.pp file to check remote disks

```
    nagios_hostgroup { "remote-disks":
        alias   => "Remote Disk Checks",
        members => "db-d,apps-d,backup-d",
        target  => "/etc/nagios4/conf.d/hostgroups.cfg",
        mode    => "0444",
    }

    nagios_service { "check-disk-nrpe":
        use                     => "generic-service",
        hostgroup_name          => "remote-disks",
        service_description     => "Root Disk Usage",
        check_command           => "check_nrpe!check_sdb1",
        target                  => "/etc/nagios4/conf.d/services.cfg",
        mode                    => "0444",
    }

```

![image](https://github.com/user-attachments/assets/6056b92a-8999-499c-8b60-270b0f103686)

Include nagios_nrpe in db node in site.pp

![image](https://github.com/user-attachments/assets/1c102ba4-881f-4204-945c-1b2f1ecec1af)

```
node 'db-d.oe2.org.nz' {
  include sudo
  include ntp_service
  include mariadb
  include nagios_nrpe  
  package { 'vim': ensure => present }
}
```
![image](https://github.com/user-attachments/assets/2c42ab18-d19e-4d92-9410-18a793d6d973)

Apply the configuration of the puppet module in the db server

![image](https://github.com/user-attachments/assets/3ed3b19b-be5f-45e2-8501-033770d2389a)

Run the command `/usr/lib/nagios/plugins/check_nrpe -H db-d -c check_sdb1` to check that the disk can be successfully read

![image](https://github.com/user-attachments/assets/cd3c3faa-bc20-46ff-a897-9e5e950cdd2a)

***

### Challenges

The module failed to apply because a user called nagios doesn't exist

![image](https://github.com/user-attachments/assets/b7ca7384-fcbd-4c58-a597-147407042505)

Fixed the issue by declaring a user in the install.pp file of the nagios_nrpe module instea

![image](https://github.com/user-attachments/assets/0689e6c4-c30b-4f54-9938-c0bc26f19d0c)

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=245

***