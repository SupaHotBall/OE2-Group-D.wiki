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

***

### Challenges

***

### External Resources

***

### Ticket Reference 

***