# OVA image files (for vmware, etc)

If you don't want to set up everything yourself, there are vmware OVA files for running the latest version of diskover/diskover-web and worker bots. Fastest and best way to get up and running with diskover. **Sponsoring diskover on [Patreon](https://www.patreon.com/shirosaidev) gets you access to the OVA download links.**

**The image files are running Ubuntu Server 18.04 LTS 64-bit. Default user login is diskover/diskover. If you want to run bots or crawler as root, use sudo command.**

**You will need an app auth token to run diskover, create an account at https://diskoverspace.com/diskover/ to get your auth token. You can learn more about the auth token on the [wiki](https://github.com/shirosaidev/diskover/wiki/Auth-token).**

**See [updating section](#updating-to-the-latest-version-of-diskoverdiskover-web) to get the latest version of diskover once the vm is up and running.**

## Difference between the OVA files

There are two ova image files, **diskover_ver.ova** is for the main crawl job dispatcher, queue and web software for diskover and diskover-web (Python2/3, Elasticsearch, Oracle Java, Redis, RQ, Nginx, PHP, Kibana, etc). Bots can also be run in this vm.

**diskover_workerbot_ver.ova** contains just Python and the files necessary to run the worker bots (it's a lean minimal install designed to run many bots on multiple vm hosts to help with crawl). (optional)

## Importing to VMware esxi

The ova's were created using VMware ovftool 4.2.0, sha1 algorithm and level 9 compression. You can import into esxi using this tool https://www.vmware.com/support/developer/ovf/ .

***

## Configure diskover_ver.ova for your environment

After you have imported the ova into vmware, etc, you will have to make a few changes to the virtual machine.

1. Adjust cpu/memory for your environment. I built it using 2 processor cores and 1gb memory but it would be ideal this is 8+ processor cores and 16+ gb memory ( depending on how many bots/parallel crawls you want to run in this single vm, Elasticsearch/Redis like memory :) ). You may need to upgrade the ova's hardware version number to increase cpu/ram, it was built with version 7 for compatibility.

2. Adjust network adapter(s), was built using share/nat mode and dhcp.

3. The primary virtual hard disk is 20 gb for the OS and applications. You will need to attach another hard disk which will be used for Elasticsearch data (indices, logs, etc). Depending on amount of files being indexed, your indices could be 50+ GB each. Ideally you will want to use locally attached ssd disk on the host (nfs data storage will be slow for ES).

4. Once you've made these adjustments and booted into the OS you will need to set up your new hard disk and make a few config changes.

* Change the password for the diskover user, default password is diskover.
* Adjust date/time/timezone and ntp for your location.
* Adjust apt repository download mirrors for your location.
* Copy diskover.cfg.sample to diskover.cfg in /usr/local/diskover and make any changes you want for your env.
* Edit diskover-bot-launcher.sh in /usr/local/diskover and set the amount of worker bots (processes) you want to start (default is 8).
* Partition and format (make a new filesystem using ext4) on the second virtual hard disk, mount it and set it to mount at boot.
* Move (not copy) over any existing directories/files from old es data dir /var/lib/elasticsearch/ (this directory needs to be empty after for ES to start). Set owner/group of second disk mount point directory and all dirs/files to elasticsearch:elasticsearch.
* Adjust Elasticsearch data directory paths (data and log dir) in /etc/elasticsearch/elasticsearch.yml and /etc/default/elasticsearch for your new virtual hard drive mount point path. You will need to use sudo (sudo -s) to edit the files in /etc/elasticsearch.
* Adjust java jvm heap size (image is set to 512mb), you will want to adjust to half of your vm memory (up to max 31 gb heap size). This can be set in /etc/elasticsearch/jvm.options.
* Restart elasticsearch `sudo systemctl restart elasticsearch`
* Check ES is running with `sudo systemctl status elasticsearch`
* Check ES with `curl 'http://localhost:9200/?pretty'`
* Set permissions for nginx user for diskover-web settings files
```sh
$ cd /var/www/diskover-web/src/diskover && sudo chown www-data:www-data Constants.php
$ cd /var/www/diskover-web/public && sudo chown www-data:www-data *.txt
```

5. Everything is set to start on boot already, Elasticsearch, Kibana, Redis, rq-dashboard, diskover-web and bind to ip 0.0.0.0 (all interface).

6. ufw (Ubuntu's built-in firewall) is deactivated by default, if you want to protect it with ufw firewall please enable and configure. (ES is on port 9200, Kibana 5601, Redis 6379, rq-dashboard 9181, diskover-web 8000)

7. diskover is located in /usr/local/diskover and diskover-web is in /var/www/diskover-web

8. If you would like to have bots in this vm start up on boot, you can create a systemd service for running diskover-bot-launcher.sh. To set the amount of bots to start, edit /usr/local/diskover/diskover-bot-launcher.sh.

Create the systemd service

```sh
$ cd /etc/systemd/system
$ sudo touch diskover-bot-launcher.service
```

Edit diskover-bot-launcher.service and add

```
[Unit]
Description=diskover worker bot launcher

[Service]
Type=oneshot
User=diskover
Group=diskover
WorkingDirectory=/usr/local/diskover
ExecStart=/usr/local/diskover/diskover-bot-launcher.sh
ExecStop=/usr/local/diskover/diskover-bot-launcher.sh -k && sleep 3
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Save the file and run

```sh
$ sudo systemctl daemon-reload
$ sudo systemctl enable diskover-bot-launcher.service
$ sudo systemctl start diskover-bot-launcher.service
$ sudo systemctl status diskover-bot-launcher.service
```

***

## Configure diskover_workerbot_ver.ova for your environment (optional)

After you have imported the ova into vmware, etc, you will have to make a few changes to the virtual machine.

1. Adjust cpu/memory for your environment. I built it using 2 processor cores and 512mb memory but it would be ideal this is at least 4 processor cores and 1-2gb memory ( depending on how many bots you want to run in this single vm, default is 8 bots (processes) ). You may need to upgrade the ova's hardware version number to increase cpu/ram, it was built with version 7 for compatibility.

2. Adjust network adapter(s), was built using share/nat mode and dhcp.

3. The primary virtual hard disk is 20 gb for the OS and applications.

4. Once you've made these adjustments and booted into the OS you will need to make a few config changes.

* Change the password for the diskover user, default password is diskover.
* Adjust date/time/timezone and ntp for your location.
* Adjust apt repository download mirrors for your location.
* Copy diskover.cfg.sample to diskover.cfg in /usr/local/diskover. Edit diskover.cfg and set your redis host and elasticsearch host, this is used by diskover_worker_bot.py.
* Edit diskover-bot-launcher.sh in /usr/local/diskover and set the amount of worker bots (processes) you want to start (default is 8).
* Restart diskover-bot-launcher service `sudo systemctl restart diskover-bot-launcher` (auto starts at boot)
* By default this systemd script is set to run diskover-bot-launcher.sh and all bots using the diskover user. If you want the bots to run as root user you will have to edit the systemd script in /etc/systemd/system/diskover-bot-launcher.service and reload systemd using `sudo systemctl daemon-reload` and then restart diskover-bot-launcher service.

5. diskover is located in /usr/local/diskover.

6. **You need to create identical nfs/cifs mount point paths as used by the main diskover.py crawler/dispatcher in the other vm.**


***

## Updating to the latest version of diskover/diskover-web

To update to the latest release of diskover/diskover-web, run `update-diskover.sh` as diskover user (all diskover directories are owned by this user). If you get an error about local changes being overwritten by merge, run

```sh
$ cd /usr/local/diskover && git fetch --all && git reset --hard origin/master
$ cd /var/www/diskover-web && git fetch --all && git reset --hard origin/master
$ update-diskover.sh
```

Check if you have the latest recommended versions of Python modules using pip3

```sh
$ cd /usr/local/diskover && pip3 install -r requirements.txt
```