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

***

### Challenges

***

### External Resources

***

### Ticket Reference 

***