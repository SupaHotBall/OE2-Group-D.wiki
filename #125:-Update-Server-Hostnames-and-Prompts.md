# Task
1. Open PuTTY.
2. Enter the IP address of the target server.
3. Click Open.
4. Login using SSH credentials.

## Steps Taken
### Management Server

* Image from management server:

![image](https://github.com/user-attachments/assets/f73a5110-8978-4441-b239-bfe0ed13b131)

* Image for the hostname changed

![image](https://github.com/user-attachments/assets/b1ef9dec-e0d3-4e68-be20-1cd9f5b5dfc9)

* To ensure the hostname remains after a reboot
* Code: `sudo nano /etc/hosts`

![image](https://github.com/user-attachments/assets/51f4020f-5509-4a61-af47-24871b079456)

* Customize the shell prompt
* Code: `nano ~/.bashrc`
* And paste this `export PS1="[\u@Mgmt \W]\$ "` at the bottom of the script

![image](https://github.com/user-attachments/assets/7bbf79f7-1872-499d-be1c-8342f0b9de3e)

* Apply the changes
* Code: `source ~/.bashrc`

![image](https://github.com/user-attachments/assets/ef2db6d2-4a45-4a91-a620-9ae270ed70a0)

## App Server

* Image from app server:

![image](https://github.com/user-attachments/assets/13250261-f1f6-4f15-93ce-3620ef2241c7)

* Image for the hostname changed

![image](https://github.com/user-attachments/assets/6f4ff5bb-8260-47a7-8d3f-0935bca7a13c)

* To ensure the hostname remains after a reboot
* Code: `sudo nano /etc/hosts`

![image](https://github.com/user-attachments/assets/4404517d-6b25-404c-bca1-11ec4ae728cf)

* Customize the shell prompt
* Code: `nano ~/.bashrc`
* And paste this `export PS1="[\u@Apps \W]\$ "` at the bottom of the script

![image](https://github.com/user-attachments/assets/696fe70c-f57e-4f92-aa10-d0c6662cf3f1)

* Apply the changes
* Code: `source ~/.bashrc`

![image](https://github.com/user-attachments/assets/5a3d01f0-0285-48e7-898a-aed1745e6dfe)


## DB Server

* Image from db server:

![image](https://github.com/user-attachments/assets/0464247f-c911-4590-83ab-79758198e8ef)

* Image for the hostname changed

![image](https://github.com/user-attachments/assets/0c9a94bc-113f-4c11-b2ab-a9487d7160c0)

* To ensure the hostname remains after a reboot
* Code: `sudo nano /etc/hosts`

![image](https://github.com/user-attachments/assets/230e468b-c1d1-41ef-aa8a-29206020f4b7)

* Customize the shell prompt
* Code: `nano ~/.bashrc`
* And paste this `export PS1="[\u@Db \W]\$ "` at the bottom of the script

![image](https://github.com/user-attachments/assets/69442f02-3369-46bc-a026-9d265a3ff651)

* Apply the changes
* Code: `source ~/.bashrc`

![image](https://github.com/user-attachments/assets/7c15b04e-5414-4e11-8032-cbacb3ef6f10)


### Backup Server

* Image from backup server:

![image](https://github.com/user-attachments/assets/b86f6a26-a31e-41d5-a3f3-ac3f7926c521)

* Image for the hostname changed

![image](https://github.com/user-attachments/assets/30efbc19-9a8b-4600-8211-1b02475583a4)

* To ensure the hostname remains after a reboot
* Code: `sudo nano /etc/hosts`

![image](https://github.com/user-attachments/assets/982110af-ba37-4748-beb8-7727bd0a5fa9)

* Customize the shell prompt
* Code: `nano ~/.bashrc`
* And paste this `export PS1="[\u@Backup \W]\$ "` at the bottom of the script

![image](https://github.com/user-attachments/assets/e6a36774-813f-4e4f-a200-ffbe34e5e5a9)

* Apply the changes
* Code: `source ~/.bashrc`

![image](https://github.com/user-attachments/assets/0992e17d-630f-4ac3-8445-4b745894a6c8)

### Challenges
N/A
***

### External Resources
N/A
***

### Ticket Reference
https://rt.dataraster.com/Ticket/Display.html?id=125
***
