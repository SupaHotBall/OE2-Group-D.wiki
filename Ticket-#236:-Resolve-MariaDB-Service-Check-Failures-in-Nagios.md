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




***

### Challenges

***

### External Resources

***

### Ticket Reference 

***




