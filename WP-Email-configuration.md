* Install terminus secrets: https://github.com/pantheon-systems/terminus-secrets-plugin
* Set a secret for each site (dev,test,live) with the key 'SMTP_PW' and the correct value (ask for it)

```
terminus secrets:set [site].[dev,test,live] SMTP_PW [redacted]
```
* Activate the plugin 'WP Mail SMTP'
* In the settings for WP Mail SMTP:
    * From Email: libsys-mailer@cornell.edu
    * Force From Email: checked
    * From Name: Cornell University Library Web Site
    * Force From Name: checked
    * Mailer: Other SMTP
    * Return Path: checked
    * SMTP Host: email-smtp.us-east-1.amazonaws.com
    * Encryption: TLS
    * SMTP Port: 587
    * Authentication: On
    * SMTP Username: AKIAINBXRW2V76XX56BQ
    * SMTP Password: [should be set already from the terminus secret]
* Click on Save Settings
* Go to the Email Test tab
* Add your email address to the Send To field and click Send Email
* You should get an email