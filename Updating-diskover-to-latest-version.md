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