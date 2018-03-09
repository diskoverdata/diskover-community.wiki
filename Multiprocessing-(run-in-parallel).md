## diskover-mp.sh

To run multiple diskover.py processes, diskover includes a helper shell script `diskover-mp.sh` which will run parallel crawls (one for each directory in ROOTDIR).

**Requires GNU parallel https://www.gnu.org/software/parallel/**

To see a list of options run `sh diskover-mp.sh -h`.

**Before running, edit the file and adjust settings at top of file for your environment.**

## How to use

`$ sh diskover-mp.sh /path/to/crawl`

## Root dir's directory size

If running parallel crawls, you should update and calculate the rootdir's (path you started crawl from with -d flag) size and item counts after parallel crawls finish using the -c flag. This is required for analytics in diskover-web to work properly.

`python diskover.py -i diskover-indexname -c -d /path/to/rootdir`

**note: if using diskover-mp.sh, it does this automatically at the end.**


diskover-mp.sh cli options:


`Usage: diskover-mp.sh [OPTION] [ROOTDIR]`

`Options:`

  `-i name, --index name              diskover ES index name (default diskover-index)`
  `-p n, --procs n                    maximum parallel job processes, can be % of cpu`
                                     `cores (100%, 200%, etc) or num (8, 20, etc),`
                                     `0 to run as many as possible (default 100%)`
  `-w n, --dirthreads n               maximum dir meta crawler threads to use per process,`
                                     `a good start is cores x 2 (default 4)`
  `-W n, --filethreads n              maximum file meta crawler threads to use per process,`
                                     `a good start is cores x 2 (default 4)`
  `-t n, --threads n                  maximum threads to calc root dir size (default 8)`
  `-d n, --mindepth n                 minimum depth level to find directories for`
                                     `crawling from ROOTDIR (default 1)`
  `-m n, --maxdepth n                 maximum depth to let diskover crawl from`
                                     `mindepth (default 100)`
  `-o "opts", --diskoveropt "opts"    diskover cli options, put in quotes (default -s 1)`
  `-l path, --joblog path             parallel job log file path`
                                     `(default /tmp/diskover-mp-joblog)`
  `-v, --version                      displays version and exits`
  `-h, --help                         displays this help message and exits`

`diskover multiproc parallel scanner v1.2`

`Runs diskover.py in parallel for each directory in ROOTDIR.`

`Requirements: gnu parallel, python, diskover.py`
`Adjust default paths and settings at top of script`