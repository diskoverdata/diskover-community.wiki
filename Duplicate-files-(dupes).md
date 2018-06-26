To find duplicate files in an existing index (after crawl finishes), run:

`python diskover.py -i <INDEX> --finddupes`.

Files which have same [filehash](https://github.com/shirosaidev/diskover/wiki/Elasticsearch#filehash) will have their first and last few bytes compared and also MD5 sum comparison to verify if actual duplicate file. If they  are duplicates, the files will have their `dupe_md5` field set to their md5sum. Default for new crawls sets `dupe_md5` to "" (empty). You can also set minimum file size (MB) using `-s` or `--minsize`. Run more diskover_worker_bots.py to help with the dupe checking redis queue.

In the config file there is a `readsize` option under `dupescheck` section for adjusting the amount of bytes to read in at a time (to avoid loading whole file into memory). Adjust this depending on the size of the files being md5 sum checked. 65536 bytes (64KB) is the default.

Also in the config is `checkbytes` setting under `dupescheck`section for adjusting bytes (default 64 bytes) to check at start and end of file before doing md5 sum check, and a setting for `maxsize` (in bytes, default 1GB) for setting the maximum file size to check.

diskover-web dupes analytics
![diskover-web dupes](https://github.com/shirosaidev/diskover-web/blob/master/docs/diskover-web-dupes-screenshot.png?raw=True)

Kibana dupes dashboard
![kibana-screenshot](https://github.com/shirosaidev/diskover/blob/master/docs/kibana-dashboard-dupes-screenshot.png?raw=True)