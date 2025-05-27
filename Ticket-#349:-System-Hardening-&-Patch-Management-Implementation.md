### Task 

**📌 Early this week, our systems underwent changes and experienced some external attacks.**

Today, we must conduct system-wide updates on all assigned servers using Puppet, and apply basic system hardening techniques.
Your team manager is able to provide some guide, and you are also encouraged to research
and seek clarification as needed.

**📌 Implementation Tasks**
- Update all system packages across all assigned servers using Puppet.
- Ensure servers are up to date with the latest security patches.
- Configure automatic updates via Puppet manifests.

**Harden SSH settings using Puppet by:**
- Disabling root login
- Set a LoginGraceTime and maximum authentication attempts.

**Configure the fail2ban service to stop brute force password attacks (against SSH on port 22):**
- Install Fail2Ban on each assigned server
- For guide, refer to https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-ubuntu-20-04
- Copy and customize the configuration:
- Edit jail.local to monitor the SSH service and configure banning thresholds (e.g., maxretry = 4).
**Specify a ban time of 30 minutes, a find time of 15 minutes and set the maximum number of incorrect passwords attempts to 4.**
**You may need to restart the SSH and fail2ban services after applying your configuration**
- Ensure configuration is applied via Puppet and the service is started/enabled.

**Regularly Monitor SSH Logs:**
- Monitor /var/log/auth.log for suspicious SSH login behavior.
- Configure Nagios to track this log and alert based on repeated failed logins.
- Document your monitoring rules and test them by simulating failed login attempts.

**Automate the Configuration Using Puppet**
- Use one or more Puppet manifests to apply all above configurations.
- Ensure Puppet runs without error and changes apply across all four assigned servers.
- Ensure servers are up to date with the latest security patches.


**📌 Validation Procedures**
**Verify that:**
- System packages are up-to-date (apt list --upgradable returns no packages)
- /etc/ssh/sshd_config reflects the hardened settings
- Root login is successfully disabled
- Confirm Puppet reports show successful application with no errors
- Simulate failed SSH login attempts and verify Fail2Ban bans IPs.
- Confirm fail2ban-client status shows SSH jail active and banning.
- Review /var/log/auth.log to confirm monitoring logic works.
- Ensure Nagios alerts are triggered for repeated failed SSH attempts.

**📌 Acceptance Criteria**
- ✔ All assigned servers are updated and configured via Puppet
- ✔ SSH root login is disabled, and hardened configs are in place
- ✔ Fail2Ban is installed, configured, and active via Puppet
- ✔ SSH log monitoring via Nagios is operational
- ✔ Puppet manifests are idempotent and well-documented
- ✔ Provide evidence:
- Screenshots of commands and statuses (Fail2Ban, logs, Nagios alerts)
- Puppet manifest code
- Explanation of the steps taken and their importance

**📄 Documentation & Deliverables:**
- Clear documentation with evidence of before and after logs
- If you create any script, provide a clear description of how the script works
- Well-commented Puppet manifests (*.pp files)
- Screenshots showing before/after system state
- Screenshots of SSH brute-force simulation and response
- Brief report explaining each hardening step and validation outcome
***

### Steps Taken

**Step 1: Create Puppet Module Structure**

- File: system_hardening

```bash
sudo mkdir -p /etc/puppetlabs/code/modules/system_hardening/{manifests,files,templates}
```

**This sets up a reusable module where we’ll put all system updates, SSH hardening, Fail2Ban setup, and monitoring rules.**

**Step 2: Apply System-Wide Package Updates via Puppet**

- File: manifests/update.pp

```bash
class system_hardening::update {
  exec { 'system-update':
    command => '/usr/bin/apt update && /usr/bin/apt -y upgrade',
    path    => ['/usr/bin', '/bin'],
    unless  => '/usr/bin/apt list --upgradable | grep -v "Listing..." | grep -q .',
  }
}
```

**Updates all installed packages on the system unless there’s nothing left to upgrade.**

**Step 3: Enable Automatic Security Updates**

- File: manifests/autoupdate.pp

```bash
class system_hardening::autoupdate {
  package { 'unattended-upgrades':
    ensure => installed,
  }

  file { '/etc/apt/apt.conf.d/20auto-upgrades':
    content => "APT::Periodic::Update-Package-Lists \"1\";\nAPT::Periodic::Unattended-Upgrade \"1\";\n",
    mode    => '0644',
  }

  service { 'unattended-upgrades':
    ensure => running,
    enable => true,
  }
}
```

**Makes the system auto-install security patches every day.**

**Step 4: Harden SSH Configuration**

- File: manifests/ssh_hardening.pp

```bash
class system_hardening::ssh_hardening {
  file_line { 'Disable root login':
    path  => '/etc/ssh/sshd_config',
    line  => 'PermitRootLogin no',
    match => '^PermitRootLogin',
  }

  file_line { 'Set LoginGraceTime':
    path  => '/etc/ssh/sshd_config',
    line  => 'LoginGraceTime 30',
    match => '^LoginGraceTime',
  }

  file_line { 'Set MaxAuthTries':
    path  => '/etc/ssh/sshd_config',
    line  => 'MaxAuthTries 3',
    match => '^MaxAuthTries',
  }

  service { 'ssh':
    ensure => running,
    enable => true,
    subscribe => File['/etc/ssh/sshd_config'],
  }
}
```

**Makes SSH safer by:**
- Disabling root login
- Setting login timeout
- Limiting incorrect password attempts

**Step 5: Install and Configure Fail2Ban**

- File: manifests/fail2ban.pp

```bash
class system_hardening::fail2ban {
  package { 'fail2ban':
    ensure => installed,
  }

  file { '/etc/fail2ban/jail.local':
    content => "
[sshd]
enabled = true
port = ssh
logpath = /var/log/auth.log
maxretry = 4
findtime = 900
bantime = 1800
",
    mode => '0644',
  }

  service { 'fail2ban':
    ensure => running,
    enable => true,
  }
}
```

**Protects SSH from brute-force attacks:**
- Bans IPs with 4 failed attempts
- Ban lasts 30 minutes
- Checks log every 15 minutes


***

### Challenges

***

### External Resources

***

### Ticket Reference 

***