```
usage: diskover.py [-h] [-d PATH] [-m DAYS] [-s BYTES] [-e] [-t THREADS]
                   [-i INDEX] [-n] [-b] [-M MAXDEPTH] [-r] [-R] [-c] [-f FILE]
                   [-D] [-C INDEX2] [-B] [-l] [--gourcert] [--gourcemt]
                   [--nice] [-q] [-v] [--debug] [--progress] [--listplugins]
                   [-V]

optional arguments:
  -h, --help            show this help message and exit
  -d PATH, --rootdir PATH
                        Directory to start crawling from (default: .)
  -m DAYS, --mtime DAYS
                        Minimum days ago for modified time (default: 0)
  -s BYTES, --minsize BYTES
                        Minimum file size in Bytes (default: 1 Bytes)
  -e, --indexemptydirs  Index empty directories (default: don't index)
  -t THREADS, --threads THREADS
                        Number of threads to use (default: 8)
  -i INDEX, --index INDEX
                        Elasticsearch index name (default: from config)
  -n, --nodelete        Add data to existing index (default: overwrite index)
  -b, --breadthfirst    Breadthfirst crawl (default: depthfirst)
  -M MAXDEPTH, --maxdepth MAXDEPTH
                        Maximum directory depth to crawl (default: 100)
  -r, --reindex         Reindex (freshen) directory (non-recursive)
  -R, --reindexrecurs   Reindex directory and all subdirs (recursive)
  -c, --calcrootdir     Calculate rootdir size/items (after parallel crawls)
  -f FILE, --file FILE  Index single file
  -D, --finddupes       Find duplicate files in existing index and update
                        their dupe_md5 field
  -C INDEX2, --copytags INDEX2
                        Copy tags from index2 to index
  -B, --crawlbot        Starts up crawl bot to scan for dir changes in index
  -l, --listen          Open socket and listen for remote commands
  --gourcert            Get realtime crawl data from ES for gource
  --gourcemt            Get file mtime data from ES for gource
  --nice                Runs in nice mode (less cpu/disk io)
  -q, --quiet           Runs with no output
  -v, --verbose         Increase output verbosity
  --debug               Debug message output
  --progress            Only output progress (json)
  --listplugins         List plugins
  -V, --version         Prints version and exits
```