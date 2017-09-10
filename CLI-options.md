```
usage: diskover.py [-h] [-d ROOTDIR] [-m MTIME] [-s MINSIZE] [-t THREADS]
                   [-i INDEX] [-n] [--tagdupes] [--gourcert] [--gourcemt] [-v]
                   [--nice] [-q] [--verbose] [--debug]

optional arguments:
  -h, --help            show this help message and exit
  -d TOPDIR, --topdir TOPDIR
                        Directory to start crawling from (default: .)
  -m MTIME, --mtime MTIME
                        Minimum days ago for modified time (default: 30)
  -s MINSIZE, --minsize MINSIZE
                        Minimum file size in MB (default: 5)
  -t THREADS, --threads THREADS
                        Number of threads to use (default: 4)
  -i INDEX, --index INDEX
                        Elasticsearch index name (default: from config)
  -n, --nodelete        Add data to existing index (default: overwrite index)
  --tagdupes            Tags duplicate files (default: don't tag)
  --gourcert            Get realtime crawl data from ES for gource
  --gourcemt            Get file mtime data from ES for gource
  -v, --version         Prints version and exits
  --nice                Runs in nice mode (less cpu/disk io)
  -q, --quiet           Runs with no output
  --verbose             Increase output verbosity
  --debug               Debug message output
```