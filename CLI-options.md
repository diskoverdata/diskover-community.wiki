```
usage: diskover.py [-h] [-d ROOTDIR] [-m MTIME] [-s MINSIZE] [-t THREADS]
                   [-i INDEX] [-n] [-r] [-R] [--tagdupes] [-f FILE] [-l]
                   [--gourcert] [--gourcemt] [--maxdepth MAXDEPTH] [-b]
                   [--nice] [-q] [--progress] [--verbose] [--debug]
                   [--listplugins] [-v]

optional arguments:
  -h, --help            show this help message and exit
  -d ROOTDIR, --rootdir ROOTDIR
                        Directory to start crawling from (default: .)
  -m MTIME, --mtime MTIME
                        Minimum days ago for modified time (default: 0)
  -s MINSIZE, --minsize MINSIZE
                        Minimum file size in MB (default: >0MB)
  -t THREADS, --threads THREADS
                        Number of threads to use (default: 8)
  -i INDEX, --index INDEX
                        Elasticsearch index name (default: from config)
  -n, --nodelete        Add data to existing index (default: overwrite index)
  -r, --reindex         Reindex (freshen) directory (non-recursive)
  -R, --reindexrecurs   Reindex directory and all subdirs (recursive)
  --tagdupes            Tags duplicate files (default: don't tag)
  -f FILE, --file FILE  Index single file
  -l, --listen          Open socket and listen for remote commands
  --gourcert            Get realtime crawl data from ES for gource
  --gourcemt            Get file mtime data from ES for gource
  --maxdepth MAXDEPTH   Maximum directory depth to crawl (default: unlimited)
  -b, --breadthfirst    Breadthfirst crawl (default: depthfirst)
  --nice                Runs in nice mode (less cpu/disk io)
  -q, --quiet           Runs with no output
  --progress            Only output progress (json)
  --verbose             Increase output verbosity
  --debug               Debug message output
  --listplugins         List plugins
  -v, --version         Prints version and exits
```