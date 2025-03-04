# Task 

* Add Servers as Puppet Agents:
* Install Puppet agent software on the remaining servers.
* Configure each server to communicate with the Puppet master.
* Verify Communication:
* Ensure all agents can successfully connect to the Puppet master.
* Test the connection by applying a sample manifest.

***

# Steps Taken

## Backup Server


## App Server
**Add the puppet reporsitory**
- Code `wget https://apt.puppet.com/puppet7-release-jammy.deb`
- Code `sudo dpkg -i puppet7-release-jammy.deb`
- Code `sudo apt update`

![image](https://github.com/user-attachments/assets/ccffa712-5da5-42c0-bd30-057133e69511)

**Instakk the puppet agent package**
- Code `sudo apt install puppet-agent -y`

![image](https://github.com/user-attachments/assets/e9412929-d6b3-46e8-b1c0-37aed22bd76a)

**Configure the puppet agent**
- Code `sudo nano /etc/puppetlabs/puppet/puppet.conf`

`AND`

**Add the following lines under the [main] section**
- `server = apps-d`
- `certname = apps-d.oe2.org.nz`

![image](https://github.com/user-attachments/assets/c1c11ec5-c0da-4f46-80d9-98aba09da757)


### Challenges

***

### External Resources

***

### Ticket Reference 

***