### Task 

* Scenario
The nagios-nrpe-server service on a monitored node may unexpectedly stop, causing monitoring failures.
Instead of relying on manual fixes, your task is to simulate a self-healing mechanism using Nagios event handlers to automatically detect the failure and restart the service.

* Task Objective
- Configure Nagios to monitor the nagios-nrpe-server service on a remote host.
- Set up an event handler that automatically detect and restarts/recover crashed NRPE services on monitored hosts,
reducing manual intervention for critical monitoring failures.
- Log the recovery action for verification.

* Acceptance Criteria
- An event handler script named restart_nrpe.sh is written and tested.
- Nagios is configured to trigger the script when NRPE becomes CRITICAL.
- Stopping the service triggers auto-restart by Nagios.
- Logs confirm the healing action.
- Verification performed using Nagios web UI and system logs.

* Validation Procedures
- Confirm NRPE Is Active
- Simulate Failure (Use the Nagios web UI or check)
- Confirm the NRPE Agent Status goes to CRITICAL.
- Confirm Recovery. Nagios web UI should now show NRPE Agent Status = OK.


* Documentation & Deliverables:
- Working restart_nrpe.sh event handler.
- Logs showing detection and self-healing.
- Screenshots/logs from Nagios UI showing CRITICAL → OK recovery.
- Explanation of how your script works

***

### Steps Taken

***

### Challenges

***

### External Resources

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=337

***