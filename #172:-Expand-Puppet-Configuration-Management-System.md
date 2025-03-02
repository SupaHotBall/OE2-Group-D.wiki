### Tasks 
- Add Servers as Puppet Agents
- Verify Communication

### Steps Taken
## Install the puppet agent package
- Code `sudo apt install puppet-agent -y`

![image](https://github.com/user-attachments/assets/911d44d7-b3e5-4d09-8e4e-12b1c24b3265)

## Configure the Puppet agent
- Code `sudo nano /etc/puppetlabs/puppet/puppet.conf`
- Edit the puppet agent configuration file
- `server = backup-d`
- `certname = backup-d.oe2.org.nz`

![image](https://github.com/user-attachments/assets/2591847e-0d41-4631-b27d-84622c24555e)

## Start the puppt agent and verify it is running
- Code `sudo systemctl start puppet`
- Code `sudo systemctl status puppet`

![image](https://github.com/user-attachments/assets/c50a0c98-c4a4-4096-8901-a7057b130369)



