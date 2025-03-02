### Task 

* Set Up Puppet Master.
* Configure the management server as the Puppet master.
* Install and configure Puppet server software.
* Set Up Puppet Agents.
* Configure the other three servers as Puppet agents.
* Install Puppet agent software on each server.
* Ensure agents can communicate with the Puppet master.
* Verify that the Puppet master and agents are functioning correctly.
* Test configuration management by applying a sample manifest.

***

### Steps Taken

Update all servers using `sudo apt update && sudo apt upgrade`

![image](https://github.com/user-attachments/assets/7922c861-35d2-43a5-9efd-abb429935bc5)

Adding host entries to /etc/hosts on all servers

**Management Server**

![image](https://github.com/user-attachments/assets/d64814d1-227d-471c-8540-5f8fb95469bb)

**DB Server**

![image](https://github.com/user-attachments/assets/5dcbba8b-7be9-4acb-9970-b6e2bcb1d0cd)

**Apps Server**

![image](https://github.com/user-attachments/assets/ac8fbbfa-93c4-4ca3-8890-61230556f438)

**Backup Server**

![image](https://github.com/user-attachments/assets/55f90189-8f07-4415-827d-0dd3513c7ec2)

Test network connectivity using the ping command

![image](https://github.com/user-attachments/assets/bb9c22d1-67d1-408a-b5ad-0245cf1bfeb8)

![image](https://github.com/user-attachments/assets/edc073d8-aed6-44b8-9e08-19c19e5b18e3)

Add Puppet repo on the management server using the following code

```
 wget https://apt.puppetlabs.com/puppet7-release-jammy.deb
 sudo dpkg -i puppet7-release-jammy.deb
 sudo apt update
```

![image](https://github.com/user-attachments/assets/6907664e-ac57-4fbd-9227-d9827fd5d69d)

Install the Puppet server package 

`sudo apt install puppetserver -y`

![image](https://github.com/user-attachments/assets/b24680ba-c99d-4d3c-bd47-9eda8df0241c)

Configure the Puppet server by editing the puppet configuration file which can be found at /etc/puppetlabs/puppet/puppet.conf 

![image](https://github.com/user-attachments/assets/d35df872-a584-40e2-8bb4-92d3959d3bef)

Create the file site.pp in the manifests directory which is located at /etc/puppetlabs/code/environments/production/manifests/

![image](https://github.com/user-attachments/assets/bcfc3759-ea99-4198-aca2-dc6c28b50e8b)

Restart the Puppet server 

`sudo systemctl restart puppetserver`

![image](https://github.com/user-attachments/assets/28e29947-87cb-4108-9ca4-1d1bffbd74ed)

Start and enable the server, then verify that the Puppet server is running

```
sudo systemctl start puppetserver
sudo systemctl enable puppetserver
sudo systemctl status puppetserver
```

![image](https://github.com/user-attachments/assets/7edb644d-7882-4745-90b4-e451797ee06a)

Regenerate certificates and clean CA folders if required

https://www.puppet.com/docs/puppet/7/ssl_regenerate_certificates.html

View pending certificate requests on the puppet management server

`sudo puppetserver ca list`

![image](https://github.com/user-attachments/assets/8abd16bd-a4ca-4f00-848f-9530b9f9c8ad)

Sign the agent's certificate

`sudo puppetserver ca sign --certname <AGENT_CERTNAME>`

![image](https://github.com/user-attachments/assets/97c9fcf0-b777-4975-9509-41a0be891247)

Edit site.pp file with vim package installation configuration

![image](https://github.com/user-attachments/assets/735b75a5-a41f-41e3-b4de-d044e63c6546)

Uninstall VIM and check that the DB-server reinstalls it

![image](https://github.com/user-attachments/assets/cde75253-5040-4d45-a2b9-776cf986be1e)

***

### Challenges

CA certificates could not be fetched, this was resolved after the certificates had been signed.

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=141

***