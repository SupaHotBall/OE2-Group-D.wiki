### Task 

**Option 1: Let's Encrypt (Recommended)**
Requirements:
- Valid domain name (e.g.,group-x.op-bit.nz)
- Port 80/443 accessible from internet
- Reference Guide: https://doc.owncloud.com/server/next/admin_manual/installation/letsencrypt/using_letsencrypt.html

**- Acceptance Criteria:**
- ✔ All web traffic redirected to HTTPS
- ✔ Valid SSL certificate in place (no browser warnings)
- ✔ OwnCloud config updated with trusted domains
- ✔ Clear documentation and evidence(s) of before and after application of the certificate

**Security Considerations**
- Enable HSTS header in Apache config
- Disable TLS 1.0/1.1
- Test with: openssl s_client -connect yourserver:443

**- Documentation & Deliverables:**
- Clear documentation with evidence of before and after application of certificate
- Certificate type and expiration date
- Apache SSL configuration snippets
- Renewal process (cron jobs for Let's Encrypt)
- Browser compatibility testing results

***

### Steps Taken

**Step 1: Pre-check – Domain & HTTP Works**

![image](https://github.com/user-attachments/assets/11537b8c-ebd5-4665-83b5-0d5bd7864442)

- Result: HTTP 302 redirect to login page — proves domain resolves and port 80 is open.

**Step 2: Installed Certbot**

- Command: `sudo apt update`
`sudo apt install certbot python3-certbot-apache -y`

![image](https://github.com/user-attachments/assets/50ecbedd-3bea-413f-8d90-bb9f4489f320)

**Step 3: Ran Certbot with Apache Integration**

- Command: `sudo certbot --apache -d group-d.op-bit.nz`

![image](https://github.com/user-attachments/assets/21efb111-6866-47d6-9743-f58a3a25f371)

**Step 4: HTTPS Confirmed in Browser**

![image](https://github.com/user-attachments/assets/5d2a1ba8-1f16-4db1-8a36-444c220adcad)

**Step 5: Domain Auto-Renewal Scheduled**

![image](https://github.com/user-attachments/assets/7e669765-f044-433a-8621-8cf1a350b009)

**Step 6: Add Trusted Domain to OwnCloud**

![image](https://github.com/user-attachments/assets/6cc11135-cd5a-4f00-9c26-4c022a19fd71)

**Step 7.1: Edit the Apache SSL config**

Open the Let’s Encrypt SSL file that was generated:

- Command: `sudo nano /etc/apache2/sites-available/owncloud-le-ssl.conf`

update the following:

```
<IfModule mod_ssl.c>
  <VirtualHost *:443>
    ServerName group-d.op-bit.nz

    DocumentRoot /var/www/owncloud

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/group-d.op-bit.nz/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/group-d.op-bit.nz/privkey.pem

    Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
    SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
  </VirtualHost>
</IfModule>
```

![image](https://github.com/user-attachments/assets/a299f6dd-e17c-441f-905e-71b9fc9f38eb)

**Step 7.2: Enable headers module**

- Command: `sudo a2enmod headers`

![image](https://github.com/user-attachments/assets/05043295-183b-45c7-90f0-1486e1b7f68b)

**Step 7.3: Restart Apache**

- Command: `sudo systemctl restart apache2`

**Step 8: Final Browser Test**

![image](https://github.com/user-attachments/assets/59edb67e-0c5c-4785-a355-257776b7712b)




***

### Challenges

***

### External Resources

***

### Ticket Reference 
https://rt.dataraster.com/Ticket/Display.html?id=316&results=69fe1023dbf901c5880d937c499a0e81
***