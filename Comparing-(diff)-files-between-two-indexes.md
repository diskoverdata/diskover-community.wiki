## Heatmap, Hotdirs and Change % (diskover-web)

To use the "hotdirs" analytics and change % feature of diskover-web for showing directories and files which have changed between indices, you need to run `diskover.py` using `-H` or `--hotdirs` cli option on two completed indices (crawls finished). This will find hot dirs by calculating change percents from index2 (prev index) and update change_percent fields in index1 (newest/latest index).

`diskover.py -i diskover-index1 -H diskover-index2`

## diskover_filediffs.py (CSV file)

Another option is to compare (diff) two indexes for different files and create a csv with the different files and their filesize, mtime, ctime and atime.

This could be useful to see what was deleted since last index or what new files were added. It could also be used to compare different directory tree scan indices in different sites running different Elasticsearch (ES) hosts. It prints out the diffs and creates a csv.

### Examples

Compare files in diskover-index1 with diskover-index2 and search starting at the directory name /mnt/somedir using localhost ES host

`diskover_filediffs.py -i diskover-index1 -I diskover-index2 -d /mnt/somedir --eshost1 localhost`

Compare files in diskover-index1 on es1 server with diskover-index2 on es2 server and search starting at the directory name /mnt/somedir1 in diskover-index1 and search starting at the directory name /mnt/somedir2 in diskover-index2

`diskover_filediffs.py -i diskover-index1 -I diskover-index2 -d /mnt/somedir1 -D /mnt/somedir2 --eshost1 es1 --eshost2 es2`

Output file list only (to csv file) for diskover-index1 on localhost

`diskover_filediffs.py -i diskover-index1 -d /mnt/somedir --eshost1 localhost --filelistonly`

Compare exported csv files created by diskover_filediffs.py and generate new csv file with the diffs (could be used if no network connection to 2nd es host)

`diskover_filediffs.py --comparecsvs diskover_csv1.csv diskover_csv2.csv`


### Usage

```
usage: diskover_filediffs.py [-h] [-d ROOTDIR] [-D ROOTDIR2] [-i INDEX]
                             [-I INDEX2] [--filelistonly]
                             [--comparecsvs FILE FILE] [--eshost1 HOST]
                             [--esport1 PORTNUM] [--esuser1 USERNAME]
                             [--espass1 PASSWORD] [--es1ver7] [--eshost2 HOST]
                             [--esport2 PORTNUM] [--esuser2 USERNAME]
                             [--espass2 PASSWORD] [--es2ver7]

optional arguments:
  -h, --help            show this help message and exit
  -d ROOTDIR, --rootdir ROOTDIR
                        Directory to start searching from in ES --index
  -D ROOTDIR2, --rootdir2 ROOTDIR2
                        Set if comparing file lists with diff rootdirs,
                        example /mnt/stor1 and /mnt/stor2 or when using
                        --index2 and it is on different es host, will replace
                        --rootdir2 path with --rootdir path
  -i INDEX, --index INDEX
                        1st diskover ES index name, don't set when using
                        --comparecsvs
  -I INDEX2, --index2 INDEX2
                        2nd diskover ES index name (for comparison with
                        --index), don't set when using --filelistonly or
                        --comparecsvs
  --filelistonly        only output file list from --index and don't do
                        comparison (no --index2 required)
  --comparecsvs FILE FILE
                        compare two csv files exported from this script
  --eshost1 HOST        Elasticsearch host 1 (required if comparing ES indexes
                        or using --filelistonly)
  --esport1 PORTNUM     Elasticsearch host 1 port (default: 9200)
  --esuser1 USERNAME    Elasticsearch host 1 username, default: ""
  --espass1 PASSWORD    Elasticsearch host 1 password, default: ""
  --es1ver7             Elasticsearch host 1 is ver 7.x
  --eshost2 HOST        Elasticsearch host 2 (set if index2 is on diff host
                        than eshost1)
  --esport2 PORTNUM     Elasticsearch host 2 port (default: 9200)
  --esuser2 USERNAME    Elasticsearch host 2 username, default: ""
  --espass2 PASSWORD    Elasticsearch host 2 password, default: ""
  --es2ver7             Elasticsearch host 2 is ver 7.x
```
