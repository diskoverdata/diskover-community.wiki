## How to use auth token to run diskover community edition

diskover community requires an auth token to run. To receive your auth token, go to https://diskoverspace.com/diskover/ and create a new account.

There are two options for using your auth token:

* set auth_token in diskover.cfg diskoverspace.com section (if missing, copy from diskover.cfg.sample)
* set environment variable DISKOVER_AUTH_TOKEN="your auth token"

You also might need to **open up your firewall rules to allow http access to diskoverspace.com** if your are running diskover in a business with a company firewall blocking outside access.

### What personal info is uploaded to diskoverspace.com?

We do not collect any personal information like index names, file names or directory path names. We do collect number of files/directories indexed, number of crawls ran and total file sizes.