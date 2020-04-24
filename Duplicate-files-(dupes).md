To find duplicate files in an existing index (after crawl finishes), run:

`python diskover.py -i <INDEX> -a --finddupes`

To find dupes including any hardlinked files (default searches for files with hardlinks count == 1), run:

`python diskover.py -i <INDEX> -a --finddupes --inchardlinks`

To find dupes with a min size of 10 MB (default is 1 byte), run:

`python diskover.py -i <INDEX> -a --finddupes -s 10485760`

See more output including filehashes and num of files in each:

`python diskover.py -i <INDEX> -a --finddupes -v`


## How does diskover find dupes?

diskover uses an algorithm using 3 passes for finding duplicate files.

1. When a crawl is run, each file doc has a [filehash](https://github.com/shirosaidev/diskover/wiki/Elasticsearch#filehash) field entry which is a md5 hash of the file's filesize+mtime values, unless the index was built with `-f` or `--filehashsizeonly` which only uses filesize to generate the filehash.

2. Files which have same filehash will have their first and last few bytes (setting in diskover.cfg) compared and a md5 byte hash will be generated of the byte data (data is encoded in base64 before md5 hashing). 

3. If there are files with matching byte hashes, an MD5 checksum is performed on each file to verify if actual duplicate file. If they are duplicates, the files will have their `dupe_md5` field set to their md5 sum.

Default for new crawls sets `dupe_md5` to "" (empty). You can also set minimum file size (in bytes) using `-s` or `--minsize`. Run more diskover_worker_bots.py to help with the dupe checking redis queue.

## Dupes check settings

In the diskover config file in the `dupescheck` section you will find a few settings for dupe checking:

`readsize` - used for adjusting the amount of bytes to read in at a time (to avoid loading whole file into memory). Adjust this depending on the size of the files being md5 sum checked. 65536 bytes (64KB) is the default. You may want to increase this to 1 MB (1048576 bytes) for example if you are reading in large files.

`checkbytes` - used for adjusting bytes (default 64 bytes) to check at start and end of file before doing md5 sum check, and a setting for `maxsize` (in bytes, default 1GB) for setting the maximum file size to check. 

**It is important to set checkbytes to account for file header sizes (such as TIFF images) to something like 64 KB (65536 bytes) to avoid doing heavy md5 checks on the files (3rd phase of dupes check) if the first and last bytes being checked in 2nd phase are different. This setting can drastically speed up dupes check times.**

`threads` - used for adjusting num of threads per worker bot process used for checking each file's bytes and md5 in the filehash group the bot is processing. Default is 8 for each bot but if your machine does not have enough cpu power and you are running a lot of bots, might be better to lower this number.

## Restoring file times

If you are using a CIFS/SMB mount (no noatime mount option like NFS), you can set `restoretimes` in `dupescheck` section to have the worker bots try to restore mtime/atime back to their original times after opening any files for byte check and md5.


### diskover-web dupes analytics
![diskover-web dupes](https://github.com/shirosaidev/diskover-web/blob/master/docs/diskover-web-dupes-screenshot.png?raw=True)

### Kibana dupes dashboard
![kibana-screenshot](https://github.com/shirosaidev/diskover/blob/master/docs/kibana-dashboard-dupes-screenshot.png?raw=True)