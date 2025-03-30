### Task 

**Create Puppet Module**
- Develop a Puppet module to install and configure MariaDB on the database server.
- Include necessary configurations (e.g., files, users, groups, service)

**Apply Configuration**
- Apply the Puppet module to the database server.
- Verify that MariaDB is installed, configured, and running correctly.

**Validation**
- Test the MariaDB installation and configuration..
- Ensure the module can be reused as a template for future modules.

***

### Steps Taken
Create the Puppet module structure for the mariadb module (/etc/puppetlabs/code/modules/mariadb) on the management server.

![image](https://github.com/user-attachments/assets/607bdfe8-efbb-4c7d-8d42-a4e34ef6696b)


```
mariadb/
mariadb/files/50-server.cnf
mariadb/manifests/init.pp
mariadb/manifests/install.pp
mariadb/manifests/config.pp
mariadb/manifests/service.pp
mariadb/templates/
```
Create the 50-server.cnf file in the files subdirectory

![image](https://github.com/user-attachments/assets/813afdfd-b1b7-4eba-b5c9-ccaece7479db)

```
sudo mkdir 50-server.cnf
```
Create the init.pp file in the manifests subdirectory

![image](https://github.com/user-attachments/assets/3f80d357-72f9-4f32-a980-2669c9ba5836)

```
sudo nano init.pp
```

Edit the init.pp file with the code for managing mariadb

![image](https://github.com/user-attachments/assets/0369ef39-26dc-497c-9d6d-bed9b4ca54ac)

Create the install.pp file in the manifests subdirectory

![image](https://github.com/user-attachments/assets/b4764bed-523e-421b-a67d-824887a327a1)

```
sudo nano install.pp
```

Edit the install.pp file with the code for handles the installation of mariadb

![image](https://github.com/user-attachments/assets/6fdfb3cd-11d5-4566-9cfe-1dd8844a032c)

Create the config.pp file in the manifests subdirectory

![image](https://github.com/user-attachments/assets/4ede764e-01ab-47b5-8477-e3926746bf7d)

```
sudo nano config.pp
```

Edit the config.pp file with the code for manages the configuration of mariadb

![image](https://github.com/user-attachments/assets/1d887d49-17a2-40c4-b175-bed713edecc8)

Create the sservice.pp file in the manifests subdirectory

![image](https://github.com/user-attachments/assets/8fda3db0-95cb-4bff-93e1-6f246e383b68)

```
sudo nano service.pp
```

Edit the service.pp file with the code for ensures that the MariaDB service is running and enabled to start on boot

![image](https://github.com/user-attachments/assets/a64a6a78-f0a1-400b-bce9-8766e97d5cbb)

Applying the module in the node definition for my database server

![image](https://github.com/user-attachments/assets/265f2b66-7157-4fbe-a1f0-532d60cb8554)

Run puppet agent on db server to apply the configuration

![image](https://github.com/user-attachments/assets/43f600cc-135c-49ec-b43b-d5b6f721d7e9)

```
sudo puppet agent --server=mgmt-d --no-daemonize --verbose --onetime
``` 

Verification that the MariaDB is installed, configured and running correctly

![image](https://github.com/user-attachments/assets/fef750a1-75e3-402d-9a84-952a4fc79224)

```
sudo systemctl status mysql
```

Log in to MariaDB with the default root user and review the logs (/var/log/mysql/) to ensure there are no errors during the installation or configuration process

![image](https://github.com/user-attachments/assets/52e86091-8775-430c-bd1d-f55f9f4e5ebb)

```
sudo mysql -u root -p
```


***

### Challenges
N/A

***

### External Resources
N/A

***

### Ticket Reference 
https://rt.dataraster.com/Ticket/Display.html?id=202
***