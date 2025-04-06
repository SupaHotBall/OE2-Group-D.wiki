### Task 

**Slack Integration Setup Using Puppet Module**
- Install required Perl modules (libwww-perl, libcrypt-ssleay-perl, liblwp-protocolhttps-perl)
- Deploy Nagios Slack plugin to /usr/lib/nagios/plugins
- Configure Slack API token and channel in plugin script

**Puppet Configuration**
- Create slack.cfg with service/host notification commands
- Define Nagios contact and contactgroup resources for Slack
- Apply configuration to all monitored services requiring alerts within your nagios config manifest

**Configure alert notifications in Nagios manifests by**
- Adding the 'slackgroup' contact group to all relevant service and host definitions
- Setting appropriate notification intervals and thresholds for each service
- Applying changes through Puppet to ensure consistent configuration across all monitored nodes"

**Testing & Validation**
- Trigger test alerts by modifying disk threshold checks
- Verify Slack channel receives notifications
- Adjust notification options to balance urgency and noise

**Acceptance Criteria**
- Slack notifications received for critical/warning events
- No false alerts during testing period
- Puppet-managed configuration deployed to all servers
- Documentation includes alert response procedures
***

### Steps Taken

**Create slack_plugin in modules**

![{0C586C76-F468-45EC-A15D-047B3480A2CB}](https://github.com/user-attachments/assets/46d81870-5de6-40b9-8b8e-190d11f20c40)


***

### Challenges

***

### External Resources

***

### Ticket Reference 

***
