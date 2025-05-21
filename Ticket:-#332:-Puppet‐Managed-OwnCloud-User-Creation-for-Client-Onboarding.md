### Task 

**📌Implementation Requirements**
- You must create a Puppet module that provisions 20 OwnCloud user accounts (ocuser01 to ocuser20)
**with the following properties:**
- ✅ Unique credentials for each user (Format: ocuserXX (XX = 01-20)
- ✅ Secure passwords meeting the password policy (see below)
- ✅ Forced password change on first login
- ✅ Integration-ready with existing Puppet infrastructure
- ✅ Validation using ocuser20 (see Validation Procedures)

**📁 Puppet Module Structure**
- Your module should follow this directory layout:

- modules/owncloud_users/
- ├── manifests/
- │ ├── init.pp
- │ └── config.pp
- ├── files/
- │ └── create_oc_users.sh
- └── templates/
- └── user_list.csv.erb
**🔐 Password Policy**
- All generated passwords must:
-  Be a minimum of 10 characters
-  Contain uppercase, lowercase, and numbers
-  NOT contain special characters (client requirement)

**📌Validation Procedures**
- You must validate the implementation using ocuser20:
**Test Case (ocuser20):**
-  Verify password reset is forced on first login
-  Provide before and after evidence of the password change prompt
-  Simulate first login via OwnCloud web UI and
-  Confirm that the forced password reset works as expected

**📌 Acceptance Criteria**
 - 20 user accounts created via puppet agent -t --debug
 - ocuser20 requires password reset on first login
 - Zero manual intervention in user creation process
 - CSV file of all credentials (username/password) is generated and:
 - Delivered to the manager via ticket correspondence by the deadline (10am on Monday, 26th May, 2025)
 - Ensure fully automated process (zero manual intervention)

**📌Documentation includes:**
 - Script
 - How the module and script work
 - Evidence of password change prompt (screenshots/logs for ocuser20)
 - Final user list in CSV (with credentials)

**📦 Deliverables**
 - create_oc_users.sh – Shell script for user creation
 - user_list.csv.erb – ERB template for storing user credentials
 - Puppet module (init.pp, config.pp)
 - Validation evidence for ocuser20

**📌Post-Onboarding Notes**
 - Clients will change passwords via OwnCloud web UI
 - Password rotation will be handled automatically every 90 days via Puppet


**📌Priority:**
 - High (This ticket is part of our ongoing assessment 2 team-opertation exercise)


**⏰ Deadline**
**Submit all deliverables by:**
- 🗓️ 10am, Monday 26th May 2025

***

### Steps Taken

**Step 1.1: Create the missing folders**

```bash
sudo mkdir -p /etc/puppetlabs/code/modules/owncloud_users/files
```

![image](https://github.com/user-attachments/assets/83ed32eb-5a73-42d5-b2ce-be030ebd9084)

**Step 1.2: Open the file for editing**

```bash
sudo nano /etc/puppetlabs/code/modules/owncloud_users/files/create_oc_users.sh
```

**Paste this inside the `create_oc_users.sh`**

```bash
#!/bin/bash

CSV_FILE="/tmp/user_list.csv"
echo "username,password" > "$CSV_FILE"

for i in $(seq -w 1 20); do
  USERNAME="ocuser$i"
  PASSWORD=$(</dev/urandom tr -dc 'A-Za-z0-9' | head -c12)

  # Create OwnCloud user (simulate with occ)
  sudo -u www-data php /var/www/owncloud/occ user:add --password-from-env "$USERNAME" <<< "$PASSWORD"

  # Force password reset on first login
  sudo -u www-data php /var/www/owncloud/occ user:setting "$USERNAME" login login.resetPassword true

  echo "$USERNAME,$PASSWORD" >> "$CSV_FILE"
done

chmod 600 "$CSV_FILE"
```
**Step 2: Create the ERB Template for CSV Output**

**Command to Create the File:**

```bash
sudo nano /etc/puppetlabs/code/modules/owncloud_users/templates/user_list.csv.erb
```

**Content to Paste:**

```bash
<% @users.each do |user| -%>
<%= user['username'] %>,<%= user['password'] %>
<% end -%>
```

**Step 3.1: Create init.pp Manifest**

```bash
sudo mkdir -p /etc/puppetlabs/code/modules/owncloud_users/manifests
```

**Then**

```bash
sudo nano /etc/puppetlabs/code/modules/owncloud_users/manifests/init.pp
```

**Content to Paste:**

```bash
class owncloud_users {
  include owncloud_users::config
}
```

- This is the entry point of the Puppet module. It simply includes the config class, which contains the actual logic for file creation and execution.

**Step 3.2: Create config.pp Manifest**

```bash
sudo nano /etc/puppetlabs/code/modules/owncloud_users/manifests/config.pp
```

**Content to Paste:**

```bash
class owncloud_users::config {

  file { '/etc/puppetlabs/code/modules/owncloud_users/files/create_oc_users.sh':
    ensure  => 'file',
    mode    => '0755',
    owner   => 'root',
    group   => 'root',
  }

  exec { 'run_user_creation_script':
    command     => '/etc/puppetlabs/code/modules/owncloud_users/files/create_oc_users.sh',
    path        => ['/bin', '/usr/bin'],
    refreshonly => true,
    subscribe   => File['/etc/puppetlabs/code/modules/owncloud_users/files/create_oc_users.sh'],
  }

  file { '/tmp/user_list.csv':
    ensure  => file,
    content => template('owncloud_users/user_list.csv.erb'),
    mode    => '0600',
    owner   => 'root',
    group   => 'root',
  }
}
```

- File: Ensures the shell script is present and executable.
- Exec: Runs the script only when it changes.
- Template: Renders the CSV from the ERB template for manager delivery.



***

### Challenges

***

### External Resources

***

### Ticket Reference 

***