## Speeding up crawl times

diskover **skips empty directories and empty files** and will **only index files >= `modified time` and >= `minimum file size`** from the command line options. Excluding certain files/directories will help speed up crawl times as well. **Running with verbose logging will increase crawl times**.

For example, if you wanted to find and index files that are >= 10 MB that have been modified >= 180 days ago, you could run diskover with:

```sh
$ cd /path/you/want/to/crawl
$ sudo python /path/to/diskover.py -m 180 -s 10
```

You could also speed up the crawl by running multiple `diskover.py` processes and bulk loading into the same `diskover-<name>` index in Elasticsearch. Below is a diagram showing this example.

![diskover-diagram](https://github.com/shirosaidev/diskover/blob/master/docs/diskover-diagram.png?raw=True)

## Benchmarks

Here are some benchmarks running on my Macbook Pro, this includes time to crawl my local filesystem and index in Elasticsearch (in seconds) using the default of 2 threads and single `diskover.py` running.

```
Directories Crawled: 10001
Files Indexed: 10000
Elapsed time: 16.2423961163

Directories Crawled: 100001
Files Indexed: 100000
Elapsed time: 167.5496099
```

Here is a benchmark running on EMC Isilon storage (20 threads).

```
Directories Crawled: 8768555
Files Indexed: 1542891
Elapsed time: 27800.2159569
```