## diskover-mp.sh

To run multiple diskover.py processes, diskover includes a helper shell script `diskover-mp.sh` which will run parallel crawls (one for each directory in ROOTDIR). 

**Requires GNU parallel https://www.gnu.org/software/parallel/**

To see a list of options run `sh diskover-mp.sh -h`.

**Before running, edit the file and adjust settings at top of file for your environment.**

## How to use

`$ sh diskover-mp.sh /path/to/crawl`


diskover-mp.sh cli options:

```
Usage: diskover-mp.sh [OPTION] [ROOTDIR]

Options:

  -i name, --index name              diskover ES index name (default diskover-index)
  -p n, --procs n                    maximum parallel job processes, can be % of cpu
                                     cores (100%, 200%, etc) or num (8, 20, etc),
                                     0 to run as many as possible (default 100%)
  -w n, --workerbots n               number of worker bot processes to spawn,
                                     a good start is cores x 2 (default 8)
  -b n, --batchsize n                batch size (dir count) to send to worker bots
  -a, --adaptivebatch                adaptive batch size to send to worker bots
  -d n, --mindepth n                 minimum depth level to find directories for
                                     crawling from ROOTDIR (default 1)
  -m n, --maxdepth n                 maximum depth to let diskover crawl from
                                     mindepth (default 100)
  -o "opts", --diskoveropt "opts"    diskover cli options, put in quotes (default -s 1)
  -l path, --joblog path             parallel job log file path
                                     (default /tmp/diskover-mp-joblog)
  -v, --version                      displays version and exits
  -h, --help                         displays this help message and exits

diskover multiproc parallel scanner v1.3

Runs diskover.py in parallel for each directory in ROOTDIR.

Requirements: gnu parallel, python, diskover
Adjust default paths and settings at top of script
```