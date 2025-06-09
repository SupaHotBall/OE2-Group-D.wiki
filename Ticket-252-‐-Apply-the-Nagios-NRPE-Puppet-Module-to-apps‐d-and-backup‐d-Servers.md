### Task 

Apply the same module to the remaining servers: apps-d and backup-d. This will enable NRPE-based monitoring and prepare these servers for additional health and performance checks managed via Nagios.

Success Criteria:

* The nagios_nrpe module is applied to both apps-d and backup-d without errors
* NRPE is installed, configured, and actively running on both servers
* Disk checks (check_sdb1) are returning results from mgmt
* Both servers are visible in the Nagios web UI with working NRPE disk checks
* Configuration remains consistent with what was implemented on db-d

***

### Steps Taken

Edit the site.pp file to include the nagios_nrpe module for apps-d and backup-d 

`include nagios_nrpe`

![image](https://github.com/user-attachments/assets/dea95ced-7092-4180-9056-be72baa0d2d3)

Then run `sudo puppet agent --test` to apply the module to the servers

![image](https://github.com/user-attachments/assets/b535fdcd-1585-406a-b51c-7465d63234c4)

After the module has been applied, check that the check commands work by running them from the management server

```
/usr/lib/nagios/plugins/check_nrpe -H apps-d -c check_sdb1
/usr/lib/nagios/plugins/check_nrpe -H apps-d -c check_users
/usr/lib/nagios/plugins/check_nrpe -H apps-d -c check_load
/usr/lib/nagios/plugins/check_nrpe -H apps-d -c check_swap
/usr/lib/nagios/plugins/check_nrpe -H apps-d -c check_total_procs
/usr/lib/nagios/plugins/check_nrpe -H apps-d -c check_zombie_procs
```

![image](https://github.com/user-attachments/assets/127cae8a-4145-4e19-a28c-d9772e9d3959)

The check commands work so just repeat the same process for the remaining backup server

***

### Challenges

N/A

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=252

***