diskover enterprise customers will receive a few license files you need to copy to your diskover and diskover-web hosts.

* `diskover_ent_publickey.pem` - rsa public key cert for diskover
* `diskover_ent.lic` - user license file which contains your email address, expiry date, lic key

Copy these two files to your `<diskover dir>` directory.

Check that the file permissions are readable by the user running diskover.

* `diskover-web_ent_publickey.pem` - rsa public key cert for diskover-web
* `diskover-web_ent.lic` - user license file which contains your email address, expiry date, lic key

Copy these two files to your `<diskover-web rootdir>/src/diskover/` directory.

Check that the file permissions are readable by the user running your web server software (apache/nginx).

