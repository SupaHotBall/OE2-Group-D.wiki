# Task 

**Add Servers as Puppet Agents**
- Install Puppet agent software on the remaining servers.
- Configure each server to communicate with the Puppet master.

**Verify Communication**
- Ensure all agents can successfully connect to the Puppet master.
- Test the connection by applying a sample manifest.

***

# Steps Taken

## Backup Server
**Add the puppet reporsitory**
- Code `wget https://apt.puppet.com/puppet7-release-jammy.deb`
- Code `sudo dpkg -i puppet7-release-jammy.deb`
- Code `sudo apt update`

![image](https://github.com/user-attachments/assets/93fed3a5-7852-41d2-8209-134c53bbcace)

**Install the puppet agent package**
- Code `sudo apt install puppet-agent -y`

![image](https://github.com/user-attachments/assets/ff231d6a-6f0b-4153-bf5a-2aa66a12c5ca)

**Configure the puppet agent**
- Code `sudo nano /etc/puppetlabs/puppet/puppet.conf`

`AND`

**Add the following lines under the [main] section**
- `server = mgmt-d`
- `certname = backup-d.oe2.org.nz`

![image](https://github.com/user-attachments/assets/0f703923-c857-4b3c-8006-38c08dc5a509)

**Connect your agent to the puppet server**
- Code `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-d --no-daemonize --verbose --onetime`

![image](https://github.com/user-attachments/assets/5eae1b8c-a188-4b69-9cfd-032243965428)

**You can view pending certificate requests on the master**
- Code `sudo puppetserver ca list`

![image](https://github.com/user-attachments/assets/becee779-80b1-4d53-a14a-b0f0dbb3878b)

**sign a specific agent's certificate**
- Code `sudo puppetserver ca sign --certname backup-d.oe2.org.nz`

![image](https://github.com/user-attachments/assets/84a2d999-754c-4dbf-a826-1c3cc026f16a)

***

## App Server
**Add the puppet reporsitory**
- Code `wget https://apt.puppet.com/puppet7-release-jammy.deb`
- Code `sudo dpkg -i puppet7-release-jammy.deb`
- Code `sudo apt update`

![image](https://github.com/user-attachments/assets/ccffa712-5da5-42c0-bd30-057133e69511)

**Install the puppet agent package**
- Code `sudo apt install puppet-agent -y`

![image](https://github.com/user-attachments/assets/e9412929-d6b3-46e8-b1c0-37aed22bd76a)

**Configure the puppet agent**
- Code `sudo nano /etc/puppetlabs/puppet/puppet.conf`

`AND`

**Add the following lines under the [main] section**
- `server = apps-d`
- `certname = apps-d.oe2.org.nz`

![image](https://github.com/user-attachments/assets/c1c11ec5-c0da-4f46-80d9-98aba09da757)

**Connect your agent to the puppet server**
- Code `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-d --no-daemonize --verbose --onetime`

![image](https://github.com/user-attachments/assets/9646bc30-cde6-4ee6-bc77-e49853a7f54d)

**You can view pending certificate requests on the master**
- Code `sudo puppetserver ca list`

![image](https://github.com/user-attachments/assets/d252f597-bc68-4331-b47c-69644ba023e5)


**sign a specific agent's certificate**
- Code `sudo puppetserver ca sign --certname apps-d.oe2.org.nz`

![image](https://github.com/user-attachments/assets/f38b64a9-fa17-446d-9a53-f591dcc945cf)


### Challenges
N/A
***

### External Resources
N/A
***

### Ticket Reference 
https://rt.dataraster.com/Ticket/Display.html?id=172
***