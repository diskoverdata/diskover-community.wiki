```
usage: diskover.py [-h] [-d ROOTDIR] [-m DAYS] [-s BYTES] [-e] [-i INDEX]
                   [-I INDEX2] [-n] [-M MAXDEPTH] [-c MAXDCDEPTH]
                   [-b BATCHSIZE] [-a] [--lswalk] [-A] [-O] [-r] [-R] [-D]
                   [-C INDEX2] [-H INDEX2] [-l] [-L] [-B] [--qumulo]
                   [--s3 FILE [FILE ...]] [--dircalcsonly] [--dircalcsgen]
                   [--gourcert] [--gourcemt] [-q] [-v] [--debug]
                   [--listplugins] [-V]

optional arguments:
  -h, --help            show this help message and exit
  -d ROOTDIR, --rootdir ROOTDIR
                        Directory to start crawling from (default: .)
  -m DAYS, --mtime DAYS
                        Minimum days ago for modified time (default: 0)
  -s BYTES, --minsize BYTES
                        Minimum file size in Bytes (default: 1 Bytes)
  -e, --indexemptydirs  Index empty directories (default: don't index)
  -i INDEX, --index INDEX
                        Elasticsearch index name (default: from config)
  -I INDEX2, --index2 INDEX2
                        Compare directory times with previous index to get
                        metadata from index2 instead of off disk (requires
                        cached dir times in Redis)
  -n, --nodelete        Add data to existing index (default: overwrite index)
  -M MAXDEPTH, --maxdepth MAXDEPTH
                        Maximum directory depth to crawl (default: 100)
  -c MAXDCDEPTH, --maxdcdepth MAXDCDEPTH
                        Maximum directory depth to calculate directory
                        sizes/items (default: 100)
  -b BATCHSIZE, --batchsize BATCHSIZE
                        Batch size (dir count) for sending to worker bots
                        (default: 50)
  -a, --adaptivebatch   Adaptive batch size for sending to worker bots
                        (intelligent crawl)
  --lswalk              Use ls walk instead of scandir walk
  -A, --autotag         Get bots to auto-tag files/dirs based on patterns in
                        config
  -O, --optimizeindex   Optimize index at end of crawl (reduce size)
  -r, --reindex         Reindex directory (non-recursive)
  -R, --reindexrecurs   Reindex directory and all subdirs (recursive)
  -D, --finddupes       Find duplicate files in existing index and update
                        their dupe_md5 field
  -C INDEX2, --copytags INDEX2
                        Copy tags from index2 to index
  -H INDEX2, --hotdirs INDEX2
                        Find hot dirs by calculating change percents from
                        index2 (prev index) and update change_percent fields
                        in index
  -l, --listen          Start tcp socket server and listen for remote commands
  -L, --listentwc       Start tcp socket server and listen for messages from
                        diskover treewalk client
  -B, --crawlbot        Starts up crawl bot continuous scanner to scan for dir
                        changes in index
  --qumulo              Qumulo storage type, use Qumulo api instead of scandir
  --s3 FILE [FILE ...]  Import AWS S3 inventory csv file(s) (gzipped) to
                        diskover index
  --dircalcsonly        Calculate sizes and item counts for each directory doc
                        in existing index (done automatically after each
                        crawl)
  --dircalcsgen         During dir calcs, uses generator to yield directory
                        docs instead of waiting for all docs to be returned
                        (fills queue as ES results are returned)
  --gourcert            Get realtime crawl data from ES for gource
  --gourcemt            Get file mtime data from ES for gource
  -q, --quiet           Runs with no output
  -v, --verbose         Increase output verbosity
  --debug               Debug message output
  --listplugins         List plugins
  -V, --version         Prints version and exits
```