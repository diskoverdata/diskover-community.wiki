## Community Edition

To update to the latest version of diskover/diskover-web community, first check the directory you are running update-diskover.sh does not contain any existing downloads for diskover, remove those first. Then download the latest tar.gz versions from the https://diskoverspace.com/diskover "Downloads" page and the `update-diskover.sh` file. After downloading, edit the top of the update-diskover.sh file to include your paths to diskover/diskover-web community, and then save it and run it.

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