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

***

### Challenges

***

### External Resources

***

### Ticket Reference 

***