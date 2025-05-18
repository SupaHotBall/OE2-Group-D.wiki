### Task 

**Implementation Tasks**
- Identify critical log patterns requiring alerts
- Document normal vs. abnormal log volumes
- Establish severity thresholds (Warning: 3+ matches, Critical: 10+ matches)
- Uses efficient grep pattern matching
- Ensure your script runs as nagios user

**Validation Procedures**
- Test Cases:
- Force test errors: logger "TEST ERROR MESSAGE"
- Verify Nagios alert transitions (OK → WARNING → CRITICAL)

**Acceptance Criteria**
- ✔ Custom script detects all specified log patterns
- ✔ NRPE responds to checks within 3-10 second
- ✔ Nagios generates alerts within 5 minutes of threshold breach
- ✔ Uses efficient grep pattern matching
- ✔ Documentation includes:
- Script parameters and thresholds

**Documentation & Deliverables:**
• Clear documentation with evidence of before and after logs
• Script and clear description of how script works
• Evidence of log/syslog and alert generated in slack.

***

### Steps Taken

**Step 1: Create the custom log check script**

- Command: `sudo nano /usr/lib/nagios/plugins/check_syslog_alerts.sh`

![image](https://github.com/user-attachments/assets/8e2a3eae-8bd1-49c1-8617-868c951a5210)

**Step 2: Make the script executable**

- Command: `sudo chmod +x /usr/lib/nagios/plugins/check_syslog_alerts.sh`

**Step 3: Test script manually**

- Command: `sudo /usr/lib/nagios/plugins/check_syslog_alerts.sh`

![image](https://github.com/user-attachments/assets/d1bfef7b-55eb-47da-a660-f9e2197f9c77)

**Step 4: Simulate a log entry**

- This command writes a new log entry to /var/log/syslog that contains the keyword ERROR, which matches your script’s pattern (ERROR|CRITICAL|WARNING).

![image](https://github.com/user-attachments/assets/20d19b04-3dec-4767-bd60-0650a04436a0)

**Step 5: Open the NRPE config file (on mgmt server):**

- Command: `sudo nano /etc/puppetlabs/code/modules/nagios_nrpe/files/nrpe.cfg`

Add this line at the bottom of the file:
`command[check_syslog_alerts]=/usr/lib/nagios/plugins/check_syslog_alerts.sh`

![image](https://github.com/user-attachments/assets/2d349198-966c-40cc-bcdd-27f7413c4fc0)

**Step 6: Remote NRPE Test (on mgmt server)**

- Command: `/usr/lib/nagios/plugins/check_nrpe -H db-d -c check_syslog_alerts`

![image](https://github.com/user-attachments/assets/dcc15f1b-4d06-4982-9baa-228de8c8cc52)

**Step 7: Add New NRPE Check to Nagios Config (on mgmt server)**

- Command: `sudo nano /etc/puppetlabs/code/modules/nagios/manifests/config.pp`

![image](https://github.com/user-attachments/assets/09fa9543-2be9-464c-93c3-7eee66958406)

**Step 8: Restart Nagios (on mgmt server)**

Then you should be able to see this:

![image](https://github.com/user-attachments/assets/3d49c959-5494-46ae-8ef4-8c00bcb45a19)




***

### Challenges

***

### External Resources

***

### Ticket Reference 
https://rt.dataraster.com/Ticket/Display.html?id=321
***