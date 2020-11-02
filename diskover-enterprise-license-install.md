diskover enterprise customers will receive a few license files you need to copy to your diskover and diskover-web hosts.

* `diskover_ent_publickey.pem` - rsa public key cert for diskover
* `diskover_ent.lic` - user license file which contains your email address, expiry date, lic key

Copy these two files to your `<diskover dir>` directory.

* `diskover-web_ent_publickey.pem` - rsa public key cert for diskover-web
* `diskover-web_ent.lic` - user license file which contains your email address, expiry date, lic key

Copy these two files to your `<diskover-web rootdir>/src/diskover/` directory.

Check that the files are readable by the user running diskover and user running your web server software (apache/nginx).

### Web License Issues

diskover-web licensing requires OpenSSL installed and extension loaded in php. When loading diskover-web, if you see a message about your license being invalid, please check OpenSSL php extension is enabled and the installed openssl version.

To check openssl is enabled and working with php create a test.php file in your diskover-web public rootdir and add

```
<?php
phpinfo();
?>

```

Load test.php in your web browser and scroll down to the openssl section to verify it is loaded.

You can also run `php -i | grep -i openssl` and verify openssl support is enabled in php and using OpenSSL library.

Note: OpenSSL >= 0.9.8 is the minimal version for PHP 7.0. PHP >= 7.1.0 require OpenSSL >= 1.0.1. To check your installed openssl version, run `openssl version`.

