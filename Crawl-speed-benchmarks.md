## Speeding up crawl times

Using the cli argument -a (adaptive batch flag) will help to speed up crawl times. By default, diskover runs using a batchsize (-b flag) of 25.

diskover **skips empty files** by default (unless -s 0 flag) and will **only index files >= `modified time` and >= `minimum file size`** from the command line options. Directories which have not been modified >= `modified time` will also not be crawled or indexed. Default is 0 mtime. Excluding certain files/directories will help speed up crawl times as well. **Running with verbose logging will increase crawl times**.

**Excluding files and directories (for example .\* files/directories) is another good way to reduce crawl times and index size.**

For example, if you wanted to find and index files that are >= 1 KB (1024 bytes) that have been modified >= 180 days ago, you could run diskover with:

```sh
$ cd /path/you/want/to/crawl
$ sudo python /path/to/diskover.py -m 180 -s 1024
```

Running multiple worker bots (a good start is around cpu cores x 2) will help speed up crawls and consume the queue faster. Increasing batch size (dir count) to send to worker bots or trying -a for adaptive batch might also help.

Using the -I flag and providing a previous index will use metadata from the previous index in ES rather than stat calls to the disk when the directory modified times (last_modified) times are the same. The directory and all it's files metadata will be pulled from ES rather than off disk.

You could also speed up the crawl by running parallel `diskover.py` processes or using GNU parallel with ssh to different machines (or a render farm) and bulk loading into the same `diskover-<name>` index in Elasticsearch. Below is a diagram showing this example.

![diskover-diagram](https://github.com/shirosaidev/diskover/blob/master/docs/diskover-diagram.png?raw=True)

## Optimizing

There are several optimizations you can make for faster crawl times See [optimizing](https://github.com/shirosaidev/diskover/wiki/Optimizing) page.

## Benchmarks

Here is a benchmark (9/24/2017) running on my Macbook Pro, this includes time to crawl my local filesystem (SSD) and index in Elasticsearch (in seconds) using the default of 4 threads and single `diskover.py` running.

```
 Directories: 10360 / Skipped: 73
 Files: 49149 (51.66 GB) / Skipped: 19007 (4.74 GB)
 Elapsed time: 0h:00m:19s
```
0.00027877222842 seconds/file (0.27877223 ms/file)

Here is a benchmark (9/26/2017) running on EMC Isilon storage (4 threads) over NFS. (8 - S200's and 3 - X400's all with 10Gig on the Frontend . This was run off a VM off an ESXI host with 1gig network card 4 VCPU's  8GB RAM)

```
Directories: 902796 / Skipped: 1918
Files: 5421724 (57.17 TB) / Skipped: 44023 (690.32 MB)
Elapsed time: 2h:37m:01s
```
0.00172364363005 seconds/file (1.72364363 ms/file)