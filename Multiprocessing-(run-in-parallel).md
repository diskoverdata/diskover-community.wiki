## diskover-mp.sh

To run multiple diskover.py processes, diskover includes a helper shell script `diskover-mp.sh` which will run parallel crawls (one for each directory in ROOTDIR).

**Requires GNU parallel https://www.gnu.org/software/parallel/**

To see a list of options run `sh diskover-mp.sh -h`.

**Before running, edit the file and adjust `paths` section at top of file for your environment.**

## How to use

`$ sh diskover-mp.sh /path/to/crawl`