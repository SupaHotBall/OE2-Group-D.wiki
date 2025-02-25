### Task 

***

### Steps Taken
## Install the puppet agent package
- Code `sudo apt install puppet-agent -y`

## Configure the Puppet agent
- Edit the puppet agent configuration file
- Code `sudo nano /etc/puppetlabs/puppet/puppet.conf`
- Add the following lines under the [main] section
- `server = db-d`
- `certname = db-d.oe2.org.nz`
![image](https://github.com/user-attachments/assets/5ef9a142-b2c8-4ae7-804f-f68e22b16dd0)

## Start the puppet agent
- Code `sudo systemctl start puppet`

## Verify the puppet agent is running
- Code `sudo systemctl status puppet`
![image](https://github.com/user-attachments/assets/30fc3b22-900f-4323-8404-e1a2aed96200)


## Ping from db to mgmt server
![image](https://github.com/user-attachments/assets/e60e07c8-443e-46e3-a58c-c278f532b97e)


***

### Challenges
N/A
***

### External Resources
N/A
***

### Ticket Reference 
https://rt.dataraster.com/Ticket/Display.html?id=152
***