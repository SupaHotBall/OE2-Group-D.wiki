### Task 

* Lab 2.1 tasks completed and documented.
* Relevant systemd commands documented for service management.
* Team collaboration (if applicable) confirmed and documented.

***

### Steps Taken

Logging into server and running `pstree` command 

![image](https://github.com/user-attachments/assets/2e121afe-c3b7-4bf2-8cbb-32312f16065a)

Running command `systemctl list-unit-files --type=target`

![image](https://github.com/user-attachments/assets/75915f8e-9161-4f68-924e-b8f06a406b15)

Creating the shell script hello.sh using the code below

```bash

#!/bin/bash
while $(sleep 30);
do
    echo "Hello, systemd world"
done

```

![image](https://github.com/user-attachments/assets/5f85fa47-aaad-4594-a1ef-fc522d611b58)

Make the file executable using the command `sudo chmod +x ~/hello.sh`

![image](https://github.com/user-attachments/assets/b40f0c8a-a196-42e1-a044-77b93a1f1027)

Create unit file named hello.service in /etc/systemd/system using the code below

```bash

[Unit]
Description=Hello world service
After=systemd-user-sessions.service

[Service]
SyslogIdentifier=HelloWorldService
Type=simple
ExecStart=/home/$(whoami)/hello.sh

```

![image](https://github.com/user-attachments/assets/f7800c00-9241-48f2-a79b-a1105f8d1dc1)

Verifying that systemd recognizes the unit which was created, using the command `systemctl list-unit-files | grep hello.service`

![image](https://github.com/user-attachments/assets/7adf4f7d-31d6-4624-95fa-c3fce16a15bc)

Starting the service using the command `systemctl start hello.service`

![image](https://github.com/user-attachments/assets/0df27930-7b70-4f1f-8e5a-fa44824e75d9)

Check the service is running using the command `systemctl status hello.service`

![image](https://github.com/user-attachments/assets/d104d210-56fe-46ab-9de0-374377a917b8)

See the logged output using the command `journalctl -u hello -e`

![image](https://github.com/user-attachments/assets/3979f228-5e27-47c1-95a1-9aa225eabfbe)

***

### Challenges

The service failed to start initially because the execstart line in the hello.service file had the incorrect path. After changing to the correct path, the service started.

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=135

***