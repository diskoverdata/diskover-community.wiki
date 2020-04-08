```
usage: diskover.py [-h] [-d ROOTDIR] [-m DAYS] [-s BYTES] [-e] [-i INDEX]
                   [-I INDEX2] [-M MAXDEPTH] [-c MAXDCDEPTH] [-b BATCHSIZE]
                   [-a] [-f] [-T WALKTHREADS] [-A] [-G] [-S] [-B BLOCKSIZE]
                   [-O] [-r] [-R] [-F] [-D] [-C INDEX2] [-H INDEX2] [-l] [-L]
                   [--twcport PORT] [--replacepath PATH PATH] [--splitfiles]
                   [--splitfilesnum NUMFILES] [--chunkfiles]
                   [--chunkfilesnum NUMFILES] [--noworkerdocs] [--nowait]
                   [--inchardlinks] [--crawlbot] [--crawlapi]
                   [--storagent HOST [HOST ...]] [--s3 FILE [FILE ...]]
                   [--s3threads NUMTHREADS] [--dircalcsonly] [--gourcert]
                   [--gourcemt] [-q] [-v] [--debug] [--listplugins] [-V]

optional arguments:
  -h, --help            show this help message and exit
  -d ROOTDIR, --rootdir ROOTDIR
                        Directory to start crawling from (default: .)
  -m DAYS, --mtime DAYS
                        Minimum (+num) / maximum (-num) days ago for file
                        modified time (default: 0)
  -s BYTES, --minsize BYTES
                        Minimum file size in Bytes (default: 1 Bytes)
  -e, --indexemptydirs  Index empty directories (default: don't index)
  -i INDEX, --index INDEX
                        Elasticsearch index name (default: from config)
  -I INDEX2, --index2 INDEX2
                        Compare directory times with previous index to get
                        metadata from index2 instead of off disk (requires
                        cached dir times in Redis)
  -M MAXDEPTH, --maxdepth MAXDEPTH
                        Maximum directory depth to crawl (default: None)
  -c MAXDCDEPTH, --maxdcdepth MAXDCDEPTH
                        Maximum directory depth to calculate directory
                        sizes/items (default: None)
  -b BATCHSIZE, --batchsize BATCHSIZE
                        Batch size (dir count) for sending to worker bots,
                        setting too low could impact performance (default: 50)
  -a, --adaptivebatch   Adaptive batch size for sending to worker bots
                        (intelligent crawl)
  -f, --filehashsizeonly
                        Use filesize only for generating filehash field
                        (default: use filesize + last_modified)
  -T WALKTHREADS, --walkthreads WALKTHREADS
                        Number of threads for treewalk (default: cpu core
                        count x 2)
  -A, --autotag         Get bots to auto-tag files/dirs based on patterns in
                        config
  -G, --costpergb       Store cost per GB in files/dirs based on cost and
                        patterns in config
  -S, --sizeondisk      Store size on disk (disk usage size) using block count
                        x blocksize instead of file size
  -B BLOCKSIZE, --blocksize BLOCKSIZE
                        Blocksize (in bytes) used for --sizeondisk (default:
                        512)
  -O, --optimizeindex   Optimize index at end of crawl (reduce size)
  -r, --reindex         Reindex directory (non-recursive), data is added to
                        existing index
  -R, --reindexrecurs   Reindex directory and all subdirs (recursive), data is
                        added to existing index
  -F, --forcedropexisting
                        Silently drop an existing index (if present)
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
  --twcport PORT        Port number for tree walk client socket server
                        (default: from config)
  --replacepath PATH PATH
                        Replace path, example: --replacepath Z:\ /mnt/share/
  --splitfiles          For directories with lots of files, split meta
                        collecting of files amongst bots
  --splitfilesnum NUMFILES
                        Minimum number of files required in directory to cause
                        file split for --splitfiles, setting too low could
                        impact performance (default: 10000)
  --chunkfiles          Chunk file lists and send to worker bots when scanning
                        large directories
  --chunkfilesnum NUMFILES
                        Minimum number of files required in directory to cause
                        file chunking, setting too low could impact
                        performance (default: 1000)
  --noworkerdocs        Don't add worker docs (worker crawl stats) into
                        Elasticsearch, could help to reduce index size for
                        very large indexes
  --nowait              Don't wait for worker bots to be running before
                        enqueuing crawl jobs in RQ
  --inchardlinks        Include any number of hardlinked files when finding
                        dupes with --finddupes (default: no files with
                        hardlink count > 1)
  --crawlbot            Starts up crawl bot continuous scanner to scan for dir
                        changes in index
  --crawlapi            Use storage Restful API instead of scandir
  --storagent HOST [HOST ...]
                        Use diskover Storage Agent instead of scandir
  --s3 FILE [FILE ...]  Import AWS S3 inventory csv file(s) (gzipped) to
                        diskover index
  --s3threads NUMTHREADS
                        Number of worker threads for AWS S3 inventory file
                        importing and ES bulk uploading (default: 8)
  --dircalcsonly        Calculate sizes and item counts for each directory doc
                        in existing index (done automatically after each
                        crawl)
  --gourcert            Get realtime crawl data from ES for gource
  --gourcemt            Get file mtime data from ES for gource
  -q, --quiet           Runs with no output
  -v, --verbose         Increase output verbosity
  --debug               Debug message output
  --listplugins         List plugins
  -V, --version         Prints version and exits
```

```
usage: diskover_worker_bot.py [-h] [-b] [-L QUEUE [QUEUE ...]] [-l LOGLEVEL]

optional arguments:
  -h, --help            show this help message and exit
  -b, --burst           Burst mode (worker will quit after all work is done)
  -L QUEUE [QUEUE ...], --listen QUEUE [QUEUE ...]
                        Override what redis rq queues to listen to (default is
                        from diskover.cfg)
  -l LOGLEVEL, --loglevel LOGLEVEL
                        Set worker logging level to DEBUG, INFO, WARNING,
                        ERROR (default is INFO)
```

```
Usage: diskover-bot-launcher.sh [OPTION]

Options:

  -w n          number of worker bots to start (default 8)
  -b            burst mode (bots quit when no more jobs) (default FALSE)
  -n            run bots nicely (using nice) (default FALSE)
  -s            show all bots running
  -k            kill all bots
  -r            restart all running bots
  -R            remove any idle zombie worker bot connections in Redis
  -l n          logging level 0 = ERROR, 1 = WARNING, 2 = INFO, 3 = DEBUG (default 2)
  -V            displays version and exits
  -h            displays this help message and exits

diskover worker bot process launcher v1.6.4

Adjust default paths and settings at top of script
```