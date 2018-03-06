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