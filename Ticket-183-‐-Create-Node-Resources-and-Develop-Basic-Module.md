### Task 

- Create Node Resources:
- Define node resources for each host in the Puppet manifest.
- Test node-specific configurations.
- Create Your First Basic Module:
- Follow Lab 3.2 instructions for module creation.
- Test the connection by applying a sample manifest.

***

### Steps Taken

Create directories under /etc/puppetlabs/code/modules 

`sudo mkdir /etc/puppetlabs/code/modules/sudo`

![image](https://github.com/user-attachments/assets/400206eb-28ee-4288-a1c6-85bd2bd49d4a)

Follow the same process to create the remaining directories

```
sudo mkdir /etc/puppetlabs/code/modules/sudo/files
sudo mkdir /etc/puppetlabs/code/modules/sudo/templates
sudo mkdir /etc/puppetlabs/code/modules/sudo/manifests
```
![image](https://github.com/user-attachments/assets/89814c3e-11ee-440b-9bfb-ddf3dff4d541)

Create the file init.pp in the directory /etc/puppetlabs/code/modules/sudo/manifests

`sudo nano init.pp`

![image](https://github.com/user-attachments/assets/90c12ded-91d1-4bb0-bfc5-e378c7d1a1fb)

Edit the init.pp file with the following code

```
class sudo {
    package { 'sudo':
        ensure => present,
    }

    file { '/etc/sudoers':
        owner   => 'root',
        group   => 'root',
        mode    => '0440',
        source  => 'puppet:///modules/sudo/etc/sudoers',
        require => Package['sudo'],
    }
}

```

![image](https://github.com/user-attachments/assets/6ce8f81b-9414-4684-81af-abbc12f6df3f)

Create the directory `sudo mkdir -p /etc/puppetlabs/code/modules/sudo/files/etc/`

Then copy the sudoers file into that directory with 

```
sudo cp /etc/sudoers /etc/puppetlabs/code/modules/sudo/files/etc/sudoers
```
![image](https://github.com/user-attachments/assets/70ddfdd2-10f9-48f2-9539-d96b5c864030)

Edit the site.pp file in the manifests to include sudo under the node resource for the DB server

![image](https://github.com/user-attachments/assets/e9ec72db-d786-4909-8d4c-178714422e0c)

Set the ownership of the files/directory and all contents to the Puppet user to ensure there are no permission issues.

`sudo chown -R puppet:puppet /etc/puppetlabs/code/modules/sudo/files/`

![image](https://github.com/user-attachments/assets/e28d7c4e-ec45-4df4-8e55-8122321a14ad)

Restart the puppet server so that the changes apply.

`sudo systemctl restart puppetserver`

In the (agent) DB server, start the configuration manually

`sudo puppet agent --server=mgmt-d --no-daemonize --verbose --onetime`

![image](https://github.com/user-attachments/assets/3998380f-919d-49be-91c9-30b9c27aebc9)

To configure for the remaining servers, edit the site.pp file to include sudo in all of them.

![image](https://github.com/user-attachments/assets/cb2e2e12-0d95-4a0f-be43-e82509e4af6a)

Ensure that all ca certificates are signed by the management server.

```
sudo puppetserver ca list
sudo puppetserver ca sign --all
```
Backup Server:

![image](https://github.com/user-attachments/assets/9a195e1d-a4df-415a-bbc2-5bf72a62b39d)

Apps Server:

![image](https://github.com/user-attachments/assets/c89b36e9-fcd9-47f9-8038-6713ea960690)

***

### Challenges

I had permission issues when trying to access the puppet directories but found the command to change the ownership to Puppet which resolved the permission issues.

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=183

***