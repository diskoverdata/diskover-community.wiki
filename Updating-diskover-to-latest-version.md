## Community Edition

To update to the latest release of diskover/diskover-web

```sh
$ cd <diskover_dir> && git fetch && git pull
$ cd <diskover-web_dir> && git fetch && git pull
```

If you get an error about local changes being overwritten by merge, run first

```sh
$ cd <diskover_dir> && git fetch --all && git reset --hard origin/master
$ cd <diskover-web_dir> && git fetch --all && git reset --hard origin/master
```

Check if you have the latest recommended versions of Python modules using pip or pip3

```sh
$ cd <diskover_dir> && pip3 install -r requirements.txt
```

Check if you have the latest recommended versions of php modules using composer

```sh
$ cd <diskover-web_dir> && composer update
```

## Enterprise Edition

To update diskover Enterprise, download the `update-diskover.sh` file from the diskoverspace.com ftp server's scripts directory. After downloading, edit the top of the file to include your ftp info, paths to diskover enterprise, and then save it and run it. This will update diskover and diskover-web to latest version on ftp server.

```sh
$ chmod +x update-diskover.sh
$ ./update-diskover.sh
```

Check if you have the latest recommended versions of Python modules using pip or pip3

```sh
$ cd <diskover_dir> && pip3 install -r requirements.txt
```

Check if you have the latest recommended versions of php modules using composer

```sh
$ cd <diskover-web_dir> && composer update
```