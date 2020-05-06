diskover enterprise customers will receive a few license files you need to copy to your diskover and diskover-web hosts.

* `diskover_ent_publickey.pem` - rsa public key cert
* `diskover_ent.lic` - user license file which contains your email address, expiry date, lic key

Copy these two files to your `<diskover dir>` and `<diskover-web rootdir>/src/diskover/` directories. Check that the files are readable by the user running diskover and user running your web server software (apache/nginx).
