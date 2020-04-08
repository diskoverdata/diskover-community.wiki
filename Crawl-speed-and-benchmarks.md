## Speeding up crawl times

Using the cli argument -a (adaptive batch flag) will help to speed up crawl times. By default, diskover runs using a batchsize (-b flag) of 50. Settings for adaptive batch can be found in diskover config.

diskover **skips empty files** by default (unless -s 0 flag) and will **only index files >= `modified time` and >= `minimum file size`** from the command line options. Directories which have not been modified >= `modified time` will also not be crawled or indexed. Default is 0 mtime. Excluding certain files/directories will help speed up crawl times as well. **Running with verbose logging will increase crawl times**.

**Excluding files and directories (for example .\* files/directories) is another good way to reduce crawl times and index size.**

For example, if you wanted to find and index files that are >= 1 KB (1024 bytes) that have been modified >= 180 days ago, you could run diskover with:

```sh
$ cd /path/you/want/to/crawl
$ sudo python /path/to/diskover.py -m 180 -s 1024
```

Running multiple worker bots (a good start is around cpu cores x 2) will help speed up crawls and consume the queue faster.

You can adjust the number of tree walk threads used by diskover with the -T or --walkthreads cli arg. By default it uses cpu cores x2 for the number of threads. Experimenting with this can help to scan the directory tree faster and increase queue fill rate. Usually the default is fine.

**If you are indexing directories with many files in them, you may want to look at using --splitfiles and --splitfilesnum cli options to share the file meta collecting amongst the bots. Also if you experience slow downs in crawls when the tree walk threads are hitting large directories with many files, try using --chunkfiles and --chunkfilesnum cli options.**

Using the -I (--index2) flag and providing a previous index will use metadata from the previous index in ES rather than stat calls to the disk when the directory modified times (last_modified) times are the same. The directory and all it's files metadata will be pulled from ES rather than off disk. **Requires enabling directory times to be cached in Redis (setting in diskover.cfg). This is an advanced feature found in diskover Enterprise.**

For really large directory trees which contain directories with tons of files, You could also run a parallel crawl, see the [example script](https://github.com/shirosaidev/diskover/blob/master/scripts/parallel_crawl.sh) for running multiple diskover.py processes.

## Optimizing

There are several optimizations you can make for faster crawl times See [optimizing](https://github.com/shirosaidev/diskover/wiki/Hardware-Requirements-and-Optimizing) page.

## Benchmarks

On average, diskover crawls each file at about 0.00014311171 seconds per file. Example to crawl 1,000,000 files could take 1000000 x 0.00014311171 = 143.11171 seconds (~ 2 minutes and 30 seconds)

Mar 28, 2020, diskover v1.5.0.10
```
250,987 files / 13,018 directories 165.2 GB used (465.7 GB total)
22s elapsed crawl time, 6s dir calc time

MacBook Pro (mid 2015) Intel core i7 cpu, 16 gb ram, ssd es data/logs
1 gb mem ES java heap size
crawling local ssd
16 worker bots running on same host
```

Dec 27, 2018, diskover v1.5.0-rc26
```
1,392,049 files / 348,606 directories 20.3 TB used (24 TB total)
3m 51s elapsed crawl time

docker in unraid storage
8 worker bots running in single diskover docker container
```

Oct 4, 2018, diskover v1.5.0-rc17
```
73,150 files / 8,532 directories 101.04 GB used (111.89 GB total)
16s elapsed crawl time

MacBook Pro (late 2013) Intel core i5 cpu, 4 gb ram, ssd es data/logs
512 mb mem ES java heap size
crawling local ssd
8 worker bots running on same host
```

Aug 15, 2018, diskover v1.5.0-rc14
```
141,083 files / 58,857 directories 16.9 TB used (26.62 TB total)
58s elapsed crawl time

docker in unraid storage
8 worker bots running in single diskover docker container
```

June 15, 2018, diskover v1.5.0-rc10
```
73,939 files / 8,271 directories 107.13 GB used (111.89 GB total)
37s elapsed crawl time

MacBook Pro (late 2013) Intel core i5 cpu, 4 gb ram, ssd es data/logs
512 mb mem ES java heap size
crawling local ssd
8 worker bots running on same host
```

June 5, 2018, diskover v1.5.0-rc9
```
158,620,810 files / 2,117,367 directories 788.69 TB used (1.36 PB total)
5h 23m elapsed crawl time

Intel core i7 cpu, 16 gb ram, nvme for es data/logs (bare metal)
8 gb mem ES java heap size
crawling Quantum StorNext storage
32 worker bots running on same host
```