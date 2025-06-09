### Task 

**Investigate CRITICAL Swap Usage Alerts on Multiple Servers**

***

### Steps Taken

**Edit the Nagios service configuration file:**

```
cd /etc/nagios4/conf.d
sudo nano services.cfg
```
- Locate the `Swap Usage` service definition.
- Comment out block like:

![image](https://github.com/user-attachments/assets/77b93ae0-d370-436a-a596-964a74226b4b)

**Edit the Puppet-managed Nagios configuration to prevent overwrites:**

```
sudo nano /etc/puppetlabs/code/modules/nagios/manifests/config.pp
```
- Locate the `Swap Usage` service definition.
- Comment out block like:

![image](https://github.com/user-attachments/assets/10932aa6-df40-4143-9ed5-18cbb2eebe1c)

**Apply the Puppet changes:**

```
sudo puppet agent --test
```

**Restart the Nagios service to reflect the config changes:**

```
sudo systemctl restart nagios4
```
![image](https://github.com/user-attachments/assets/08757a2c-0d21-4b1d-a31f-19bc781976ae)





***

### Challenges

***

### External Resources

***

### Ticket Reference 
https://rt.dataraster.com/Ticket/Display.html?id=265
***