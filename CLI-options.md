```
usage: diskover.py [-h] [-d ROOTDIR] [-m MTIME] [-s MINSIZE] [-t THREADS]
                   [-i INDEX] [-n] [--tagdupes] [-f FILE] [--gourcert]
                   [--gourcemt] [--nice] [-q] [--verbose] [--debug] [-v]

optional arguments:
  -h, --help            show this help message and exit
  -d ROOTDIR, --rootdir ROOTDIR
                        Directory to start crawling from (default: .)
  -m MTIME, --mtime MTIME
                        Minimum days ago for modified time (default: 0)
  -s MINSIZE, --minsize MINSIZE
                        Minimum file size in MB (default: >0MB)
  -t THREADS, --threads THREADS
                        Number of threads to use (default: 4)
  -i INDEX, --index INDEX
                        Elasticsearch index name (default: from config)
  -n, --nodelete        Add data to existing index (default: overwrite index)
  --tagdupes            Tags duplicate files (default: don't tag)
  -f FILE, --file FILE  Index single file
  --gourcert            Get realtime crawl data from ES for gource
  --gourcemt            Get file mtime data from ES for gource
  --nice                Runs in nice mode (less cpu/disk io)
  -q, --quiet           Runs with no output
  --verbose             Increase output verbosity
  --debug               Debug message output
  -v, --version         Prints version and exits
```