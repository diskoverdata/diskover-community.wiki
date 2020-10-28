diskover enterprise customers will receive a few license files you need to copy to your diskover and diskover-web hosts.

* `diskover_ent_publickey.pem` - rsa public key cert for diskover
* `diskover_ent.lic` - user license file which contains your email address, expiry date, lic key

Copy these two files to your `<diskover dir>` directory.

* `diskover-web_ent_publickey.pem` - rsa public key cert for diskover-web
* `diskover-web_ent.lic` - user license file which contains your email address, expiry date, lic key

Copy these two files to your `<diskover-web rootdir>/src/diskover/` directory.

Check that the files are readable by the user running diskover and user running your web server software (apache/nginx).

### Web License Issues

When loading diskover-web in a browser, if you see a message about your license being invalid, please check OpenSSL php extension is working and enabled.

To check openssl is enabled and working with php create a test.php file in your diskover-web public rootdir and add

```
<?php
phpinfo();

```

Load test.php in your web browser and scroll down to the openssl section to verify it is working.

