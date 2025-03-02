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

![image](https://github.com/user-attachments/assets/c19f7708-e953-4a65-ae15-19daf9745544)


## Ping from db to mgmt server
![image](https://github.com/user-attachments/assets/e60e07c8-443e-46e3-a58c-c278f532b97e)


## Connect your agent to the puppet server manually with the following command:
- Code `sudo puppet agent --server=mgmt-x --no-daemonize --verbose --onetime`

![image](https://github.com/user-attachments/assets/c68ba728-5907-4842-a4e7-09acc7431c1c)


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