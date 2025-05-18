### Task 

- Initial Server Setup
* Access the offsite backup server at 20.40.64.18 using group credentials
* Change default password (p@ssword@oe2) immediately
* Create organized directory structure (e.g., /home/group-x/{mgmt,app,db,backup})

- Secure Authentication
* Generate SSH key pairs on each source server
* Deploy public keys to offsite backup server's authorized_keys
* Verify passwordless SSH connectivity

- Backup Script Development
* Create custom rsync scripts for each server type:
* rsync -avz -e "ssh -i /etc/backup/.ssh/id_rsa" /path/to/data/ group-x@20.40.64.18:/home/group-x/[server-type]/
- Include:
* Nagios/Puppet custom configurations
* ownCloud data and metadata
* MySQL database dumps (more on this in the next lab)
* Critical system configs and data

- Automation & Monitoring
* Implement Puppet module to:
* Distribute backup scripts
* Manage SSH keys
* Configure cron jobs (4x daily staggered schedule)
* Set up log rotation for backup operations
- Validation
* Test backup integrity checks
* Verify restore procedures
* Document backup/restore workflows

- Acceptance Criteria:
* ✔ Complete backup matrix documenting all protected assets ( If you have not already done it)
* ✔ Successful passwordless authentication to offsite backup server
* ✔ Rsync jobs running 4x daily via cron
* ✔ Puppet module managing all backup configurations
* ✔ Verified data recovery from backups
* ✔ Documentation covering:
* ✔ Backup schedule
* ✔ Data locations
* ✔ Restore procedures
* ✔ Key management

- Security Requirements:
* ✔ SSH key authentication only (password auth disabled)
* ✔ Private keys stored with 600 permissions
* ✔ Backup server access restricted to VPN
* ✔ All credentials rotated from defaults

***

### Steps Taken

Access the offsite backup server at 20.40.64.18 and change the credentials

![image](https://github.com/user-attachments/assets/39c6c87e-19f8-409b-a166-65f1d8eb1cbd)

Change the password 
`passwd`

![image](https://github.com/user-attachments/assets/5c7cd0b8-78c6-423c-9ea4-c85d75e8dc89)

Create the directory structure
`mkdir -p ~/mgmt ~/app ~/db ~/backup`

![image](https://github.com/user-attachments/assets/169d58dd-8af7-4ffd-bfbf-dc3c720da442)

Generate an SSH keypair for each source server (mgmt, apps etc.)

`ssh-keygen -t rsa -b 4096 -C "backup@group-d"` 

Save the keys in the default locations and leave the passphrase empty by hitting enter

![image](https://github.com/user-attachments/assets/cb7d97eb-1c39-40dc-b0e7-5b3c589a8810)

Add the public key to the authorized keys on the offsite backup server

`cat ~/.ssh/id_rsa.pub | ssh group-d@20.40.64.18 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`

![image](https://github.com/user-attachments/assets/3ba65cd6-1c62-442d-9b75-dfffde83ce3f)

SSH into the offsite backup server from each source server to verify they can connect passwordless to the offsite backup server

`ssh group-d@20.40.64.18`

![image](https://github.com/user-attachments/assets/c59e5ee1-bb1e-4700-8276-6db78aee2544)

Create separate directories in /etc/ in each source server to store the private key because it will be automated by a Puppet module and Puppet managed cron jobs run as root

```
sudo mkdir -p /etc/backup/.ssh
sudo cp /home/group-d/.ssh/id_rsa /etc/backup/.ssh/
sudo chmod 600 /etc/backup/.ssh/id_rsa
sudo chown root:root /etc/backup/.ssh/id_rsa
```
![image](https://github.com/user-attachments/assets/6fdd852d-7af0-4256-98f8-f76dd09bce79)

Create a backup script which stores critical files on the off site backup server. In this case in the mgmt server, it's important system config files and puppet files

`sudo nano /usr/local/bin/backup-mgmt.sh`

```
#!/bin/bash

KEY="/etc/backup/.ssh/id_rsa"
DEST="group-d@20.40.64.18:/home/group-d/mgmt/"
PUPPET_DIRS="/etc/puppetlabs/puppet /etc/puppetlabs/code/modules"
SYSTEM_CONFIGS="/etc/cron.d /etc/fstab /etc/ssh /etc/sudoers /etc/sudoers.d /etc/hostname /etc/hosts /etc/netplan"

rsync -avz -e "ssh -i $KEY" $PUPPET_DIRS $SYSTEM_CONFIGS "$DEST"
echo "[$(date)] Mgmt backup completed." >> /var/log/backup-mgmt.log
```
![image](https://github.com/user-attachments/assets/537664e8-cf89-40de-8b07-6cafadd953b4)

Run `sudo chmod +x /usr/local/bin/backup-mgmt.sh` to ensure that correct permissions are enabled so that the script can be run for testing
Then run `sudo /usr/local/bin/backup-mgmt.sh`

Once the script has ran, it should have shown that the data has transferred over

![image](https://github.com/user-attachments/assets/5d8128fb-253f-45a7-bfe1-9aeb6f77c606)

Ssh into the offsite backup server to ensure that the files have been copied over

![image](https://github.com/user-attachments/assets/6fcb4eab-0cf8-45d5-93a2-d7daedc9a7f6)

Repeat the same steps starting from moving the private keys to /etc/backup for apps, backup and db servers. The backup scripts will differ between them

backup-apps.sh:

```
#!/bin/bash

KEY="/etc/backup/.ssh/id_rsa"
DEST="group-d@20.40.64.18:/home/group-d/apps/"

OWNCLOUD_CONFIG="/var/www/owncloud/config"
OWNCLOUD_DATA="/var/www/owncloud/data"
APACHE_SITE="/etc/apache2/sites-available/owncloud.conf"

rsync -avz -e "ssh -i $KEY" \
$OWNCLOUD_CONFIG \
$OWNCLOUD_DATA \
$APACHE_SITE \
"$DEST"

echo "[$(date)] App server ownCloud backup completed." >> /var/log/backup-app.log
```
![image](https://github.com/user-attachments/assets/6939e408-d97e-4ea5-bf10-5a1693613316)

backup-backup.sh:

```
#!/bin/bash

KEY="/etc/backup/.ssh/id_rsa"
DEST="group-d@20.40.64.18:/home/group-d/backup/"

PROMETHEUS_DIR="/usr/local/bin/prometheus/"
PROMETHEUS_SERVICE="/etc/systemd/system/prometheus.service"

NODE_EXPORTER_BIN="/usr/local/bin/node_exporter"
NODE_EXPORTER_SERVICE="/etc/systemd/system/node_exporter.service"

GRAFANA_CONFIG="/etc/grafana/"
GRAFANA_DATA="/var/lib/grafana/"

SYSTEM_CONFIG="/etc/hostname /etc/hosts /etc/fstab /etc/netplan /etc/ssh /etc/sudoers /etc/sudoers.d"

rsync -avz -e "ssh -i $KEY" \
$PROMETHEUS_DIR \
$PROMETHEUS_SERVICE \
$NODE_EXPORTER_BIN \
$NODE_EXPORTER_SERVICE \
$GRAFANA_CONFIG \
$GRAFANA_DATA \
$SYSTEM_CONFIG \
"$DEST"

echo "[$(date)] Backup server Prometheus + Grafana backup completed." >> /var/log/backup-backup.log
```

![image](https://github.com/user-attachments/assets/c97105c9-98ba-40c0-83b6-6c7aa621482e)

***

Now that it's been verified that the backup scripts work, create a puppet module in the management server to begin the automation process of the backup scripts

`sudo mkdir -p /etc/puppetlabs/code/modules/backup/{manifests,files,templates}`

![image](https://github.com/user-attachments/assets/6dc60441-7032-4dea-bd9a-821a1065e10a)

Ensure that the scripts are copied into the files directory of the backup module

![image](https://github.com/user-attachments/assets/3f4403af-1dbe-4ffc-8984-a57c6ad72695)

Copied all scripts and keys into `files/`:
    - `id_rsa`, `id_rsa.pub`
    - `backup-mgmt.sh`
    - `backup-apps.sh`
    - `backup-backup.sh`

Configured `init.pp` to:
    - Deploy proper script based on hostname
    - Install SSH keys
    - Create 4x daily cron jobs

init.pp file configuration

```
class backup {

  # Create SSH directory and deploy keys
  file { '/etc/backup/.ssh':
    ensure => directory,
    owner  => 'root',
    group  => 'root',
    mode   => '0700',
  }

  file { '/etc/backup/.ssh/id_rsa':
    source => 'puppet:///modules/backup/id_rsa',
    owner  => 'root',
    group  => 'root',
    mode   => '0600',
  }

  file { '/etc/backup/.ssh/id_rsa.pub':
    source => 'puppet:///modules/backup/id_rsa.pub',
    owner  => 'root',
    group  => 'root',
    mode   => '0644',
  }

  # Mgmt server configuration
  if $::hostname == 'mgmt-d' {
    file { '/usr/local/bin/backup-mgmt.sh':
      source => 'puppet:///modules/backup/backup-mgmt.sh',
      owner  => 'root',
      group  => 'root',
      mode   => '0755',
    }

    cron { ['mgmt-2am','mgmt-8am','mgmt-2pm','mgmt-8pm']:
      ensure  => present,
      command => '/usr/local/bin/backup-mgmt.sh',
      user    => 'root',
      hour    => ['2', '8', '14', '20'],
      minute  => '0',
    }
  }

  # Backup server configuration
  if $::hostname == 'backup-d' {
    file { '/usr/local/bin/backup-backup.sh':
      source => 'puppet:///modules/backup/backup-backup.sh',
      owner  => 'root',
      group  => 'root',
      mode   => '0755',
    }

    cron { ['backup-2am','backup-8am','backup-2pm','backup-8pm']:
      ensure  => present,
      command => '/usr/local/bin/backup-backup.sh',
      user    => 'root',
      hour    => ['2', '8', '14', '20'],
      minute  => '5',
    }
  }

  # Apps server configuration
  if $::hostname == 'apps-d' {
    file { '/usr/local/bin/backup-apps.sh':
      source => 'puppet:///modules/backup/backup-apps.sh',
      owner  => 'root',
      group  => 'root',
      mode   => '0755',
    }

    cron { ['apps-2am','apps-8am','apps-2pm','apps-8pm']:
      ensure  => present,
      command => '/usr/local/bin/backup-apps.sh',
      user    => 'root',
      hour    => ['2', '8', '14', '20'],
      minute  => '10',
    }
  }

}

```
![image](https://github.com/user-attachments/assets/6583376d-3201-4293-a4a2-b9e1a913eeaa)

Create backup script for db server

```
#!/bin/bash

KEY="/etc/backup/.ssh/id_rsa"
DEST="group-d@20.40.64.18:/home/group-d/db/"
DUMP_FILE="/tmp/db-backup.sql"

# Dump all databases
mysqldump --all-databases --add-drop-table > "$DUMP_FILE"

# Transfer to offsite server
rsync -avz -e "ssh -i $KEY" "$DUMP_FILE" "$DEST"

# Clean up
rm -f "$DUMP_FILE"

# Log the result
echo "[$(date)] DB server MariaDB backup completed." >> /var/log/backup-db.log
```

Ensure that the db server backup script is added to the files folder of the backup puppet module. It also needs to be added in the hostname in the init.pp for backup and add the include the backup module for the db server in the site.pp file like the previous servers

Updated `site.pp` to include the `backup` module for:
    - `mgmt-d`
    - `apps-d`
    - `backup-d`
    - `db-d`

Applied Puppet on all source servers using:

    ```bash
    sudo puppet agent -t
    ```

    ✅ Verified:
    - SSH keys deployed
    - Scripts installed to `/usr/local/bin/`
    - Cron jobs created (2am, 8am, 2pm, 8pm)
    - Passwordless SSH and file transfers confirmed

![image](https://github.com/user-attachments/assets/9095a633-1521-48a9-9e55-6c9b50502de3)

Configure logrotate by adding it to the init configuration 

```
file { '/etc/logrotate.d/backup':
  ensure  => file,
  owner   => 'root',
  group   => 'root',
  mode    => '0644',
  content => "/var/log/backup-*.log {\n    daily\n    rotate 14\n    compress\n    missingok\n    notifempty\n    create 640 root adm\n}\n",
}
```

Then apply it to all servers with sudo puppet agent --test

![image](https://github.com/user-attachments/assets/36787a6a-8abd-4723-a2a2-966ccc8c9d78)

### Challenges

N/A

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=302

***