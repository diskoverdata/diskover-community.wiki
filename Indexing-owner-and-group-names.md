If you are crawling a cifs/smb share or nfs export and want to index user/group names instead of id numbers, you will need to set up sssd (or winbind) on your diskover host.

Ubuntu:
https://ubuntu.com/server/docs/service-sssd

Redhat:
https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system-level_authentication_guide/sssd

Once you have sssd set up, running `ls -la /mnt/crawldir` should show usernames and groupnames.

There are a few settings for usernames and groupnames in diskover.cfg "ownersgroups" section.