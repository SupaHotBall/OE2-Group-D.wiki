### Task 

**Investigate and resolve MySQL connectivity issue on db-d**

***

### Steps Taken

**Go to 50-server.cnf**

```
sudo nano 50-server.cnf
```

And change `bind-address = 127.0.0.1` to `bind-address = 0.0.0.0`

![image](https://github.com/user-attachments/assets/a4db0383-9c33-4f42-8f31-c23313b9e98d)


Apply for the change in mgmt server

and apply for the change in DB server

![image](https://github.com/user-attachments/assets/e6351d16-76f2-41c7-8c7e-9ca92bb3b8de)

Back to mgmt server and restart nagios4 server

![image](https://github.com/user-attachments/assets/58c67ceb-399f-49e4-8629-fdb15f6d8310)


***

### Challenges

***

### External Resources

***

### Ticket Reference 
https://rt.dataraster.com/Ticket/Display.html?id=261
***