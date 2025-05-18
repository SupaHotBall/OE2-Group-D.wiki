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





***

### Challenges

***

### External Resources

***

### Ticket Reference 

***