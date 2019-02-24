# diskover on FreeNAS or FreeBSD 11.2

This is a bash script for installing and running diskover and diskover-web
as a Jail on a FreeBSD or FreeNAS Jail. I will not go into detail about how to
create and maintain a Jail. So I expect that you have a FreeBSD 11.2-RELEASE Jail
running before trying this.

First off, we need bash as the script is for bash, and wget to download the script

```sh
$ pkg install wget bash
```

The script is here
```sh
$ wget http://www.andreasmartinaanerud.com/filer/diskover-installation-FreeBSD.sh
```

Then make the script runnable
```sh
$ chmod +x diskover-installation-FreeBSD.sh
```

and then its runtime.
```sh
$ /usr/local/bin/bash diskover-installation-FreeBSD.sh
```

When the script is done, then exit the Jail, and reboot it.

Now you have two options, one is to go directly into the jail console
and start issuing commands, or you can do as I have done.

This command Im running as a part of the FreeBSD Main server
startup sequence, it boots the Diskover Worker Bots.

```sh
$ iocage exec Diskover bash /usr/local/diskover/diskover/diskover-bot-launcher.sh
```

This command Im adding as a cron job, so I will weekly get a new scan of my server

```sh
$ iocage exec Diskover python3 /usr/local/diskover/diskover/diskover.py -d /PATH/TO/STORAGE -i diskover-$TODAY -a -O
```

See [reddit discussion](https://www.reddit.com/r/freenas/comments/at2p5k/diskover_storage_search_engine_and_analytics_now/).