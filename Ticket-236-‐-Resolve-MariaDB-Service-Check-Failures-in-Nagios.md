### Task 

- Diagnose Monitoring Failure:
* Review current Nagios MariaDB check configuration
* Examine service check logs and error messages
* Verify MariaDB server accessibility and credentials


- Implement Fixes per Lab 07.1:
* Update check_mysql command parameters.
* Adjust timeout and retry settings if needed.
* Validate proper database user permissions.cfg.


- Testing & Validation:
* Manually test the updated monitoring configuration.
* Verify successful checks in Nagios web interface.
* Confirm alerting works as expected.

***

### Steps Taken

Check that MariaDB is running on the DB server

`systemctl status mariadb`

![image](https://github.com/user-attachments/assets/e27c4542-9a87-4bd1-9d2d-9d07f901f199)

Test the check command manually

`/usr/lib/nagios/plugins/check_mysql -H db-d`

![image](https://github.com/user-attachments/assets/e0618853-a510-4aa6-82b3-a9dd24658086)

The output should match the error on the Nagios web interface

![image](https://github.com/user-attachments/assets/b61cedb4-1e5c-4b5a-8101-d5c11c5ae592)

Log in to MariaDB shell with the default root user

`sudo my sql -u root -p`

![image](https://github.com/user-attachments/assets/29707318-95be-4c8f-8161-391aceebe9e6)

Run the following command to perform a select query on a nonexistent database which is enough for Nagios check to pass

`GRANT SELECT ON nagiosdb.* TO 'nagios'@'13.75.179.27' IDENTIFIED BY 'mypasswd';`

![image](https://github.com/user-attachments/assets/a0800455-35f3-4996-b81c-886216775c75)

Run the command below on the management server (use the same password as the password in the query in mariadb server)

`/usr/lib/nagios/plugins/check_mysql -H db-d -u nagios -p rushhour`

![image](https://github.com/user-attachments/assets/39fd221e-b197-42e2-b49c-8984803b8715)

Edit this line in the puppet module config.pp file. It should pass in the values of the user and the password created earlier

`check_mysql_cmdlinecred!nagios!rushhour`

![image](https://github.com/user-attachments/assets/88823dc7-65fe-4c05-b1f4-9b7e33ef5c5b)

Ensure that puppet agent test is ran to apply the configuration everytime the config.pp file is updated

`sudo puppet agent --test`

![image](https://github.com/user-attachments/assets/9bc26cf7-18a6-4d27-8335-69c8547a8e2a)

Restart the nagios4 service

![image](https://github.com/user-attachments/assets/022b178d-c700-49f1-b0cd-e3a944365823)

Verify that the Nagios check is passing 

![image](https://github.com/user-attachments/assets/8af286e2-e96e-4cf6-872b-32dc9a555b8e)

***

### Challenges

The first time a user was created, the db server wouldn't connect still due to permission issues. In order to resolve this, the user was deleted and then recreated and had flush privileges applied to it. After this, connection was successful.

![image](https://github.com/user-attachments/assets/85c3b134-5993-4399-ab2d-012fa0eb68c9)

MariaDB server conf file was not configured correctly and this needs to be fixed before proceeding

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=236

***




