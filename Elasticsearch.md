This is a really good guide and I recommend reading this first to understand Elasticsearch and how to set up a cluster https://thoughts.t37.net/designing-the-perfect-elasticsearch-cluster-the-almost-definitive-guide-e614eabc1a87.

## Indices

diskover creates an index with the name from the config file or from the cli option `-i`. **If an existing index exists with the same name, you will be prompted to overwrite the index, unless `-F or --forcedropexisting` cli argument is used**. 

If you are doing crawls every week for example, you could name the indices diskover-2017.04.09, diskover-2017.04.16, diskover-2017.04.23, etc. **Index names are required to be `diskover-<string>`**.

## Creating an index per share

It could be beneficial to create an index per share and create separate mounts for each share. That way you could run parallel crawls (diskover.py processes) to different indices and would get better crawl performance.

## Combining indices
You can use one of the below after running multiple diskover.py crawl dispatchers using different rootdirs (-d /path) and wanting the data to be/appear in a single index.

Force merge:
https://www.elastic.co/guide/en/elasticsearch/reference/5.4/indices-forcemerge.html

Index aliases:
https://cambium.consulting/articles/2018/2/22/our-favorite-elasticsearch-features-part-2-index-aliases

## Ageing/retiring indices
These links may help you with managing your indices.
https://www.elastic.co/guide/en/elasticsearch/guide/current/retiring-data.html
https://www.elastic.co/guide/en/elasticsearch/client/curator/current/index.html
https://www.elastic.co/blog/managing-time-based-indices-efficiently

You could set up a cron job to run curator and delete old indices say older than 30 days if for example you were indexing every day

https://github.com/elastic/curator
https://www.elastic.co/guide/en/elasticsearch/client/curator/5.6/index.html
https://www.elastic.co/guide/en/elasticsearch/client/curator/5.6/singleton-cli.html

`curator_cli --host <es ip> delete_indices --ignore_empty_list --filter_list '[{"filtertype": "pattern", "kind": "prefix", "value": "diskover-"}, {"filtertype": "age", "source": "name", "direction": "older", "timestring": "%Y-%m-%d", "unit": "days", "unit_count": 30}]'`

## Generated fields

diskover creates the following fields for 'file' doc type:

|         Field        |                Description                  |                    Example                  |
|----------------------|---------------------------------------------|---------------------------------------------|
| `last_modified`      | Last modification date                      | `2017-03-15T19:26:28`                       |
| `last_access`        | Last access date                            | `2017-05-04T06:03:34`                       |
| `last_change`        | Last change date                            | `2017-04-20T05:21:49`                      |
| `indexing_date`      | Indexing date                               | `2017-05-17T06:09:12.738997`                          |
| `filesize`           | File size in bytes                          | `50502536`                                  |
| `filename`           | Original file name                          | `"mypic.png"`                               |
| `extension`          | Original file name extension                | `"png"`                                     |
| `path_parent`        | Parent path name of file (keyword)          | `"/tmp/dir1/dir2"`                          |
| `owner`              | Owner name                                  | `"cpark"`                                   |
| `group`              | Group name                                  | `"staff"`                                   |
| `hardlinks`          | Hardlink count                              | `1`                                         |
| `inode`              | Inode number                                | `652490`                                    |
| `filehash`           | MD5 hash of filesize/last_modified          | `"3a6949b4b74846a482016d0779560327"`          |
| `tag`                | File tag for diskover-web                   | `"untagged"`                                  |
| `tag_custom`         | Custom file tag for diskover-web            | `"version 8"`                                  |
| `dupe_md5`           | Duplicate file md5 sum                      | `"13703a5daa54c30216101b069c58fc3a"`                                     |

diskover creates the following fields for 'directory' doc type:

|         Field        |                Description                  |                    Example                  |
|----------------------|---------------------------------------------|---------------------------------------------|
| `filename`           | Name of directory                           | `"dir2"`                                   |
| `filesize`           | File size of directory                      | `39247234`                                      |
| `items`              | Number of files+subdirs in directory        | `40001`                                      |
| `items_files`        | Number of files in directory                | `32000`                                      |
| `items_subdirs`      | Number of subdirs in directory              | `8000`                                      |
| `path_parent  `      | Parent path of directory (keyword)          | `"/tmp/dir1"`                              |
| `owner`              | Owner name                                  | `"cpark"`                                   |
| `group`              | Group name                                  | `"staff"`                                   |
| `last_modified`      | Last modification date                      | `2017-03-15T19:26:28`                          |
| `last_access`        | Last access date                            | `2017-05-04T06:03:34`                          |
| `last_change`        | Last change date                            | `2017-04-20T05:21:49`                          |
| `hardlinks`          | Hardlink count                              | `3`                                         |
| `inode`              | Inode number                                | `652490`                                    |
| `tag`                | File tag for diskover-web                   | `"untagged"`                                  |
| `tag_custom`         | Custom file tag for diskover-web            | `"version 8"`                                  |
| `indexing_date`      | Indexing date                               | `2017-05-17T06:09:12.738997`               |
| `crawl_time`         | Elapsed time (sec) to crawl dir             | `0.245`                                         |
| `change_percent_filesize`      | Used by hotdirs                   | `11.23`                                         |
| `change_percent_items`         | Used by hotdirs                   | `2.10`                                            |
| `change_percent_items_files`   | Used by hotdirs                   | `5.18`                                      |
| `change_percent_items_subdirs` | Used by hotdirs                   | `0.0`                                    


diskover creates the following fields for 'diskspace' doc type:

|         Field        |                Description                  |                    Example                  |
|----------------------|---------------------------------------------|---------------------------------------------|
| `path`               | Path of directory crawled (keyword)         | `"/tmp/dir1"`                                 |
| `total`              | Total disk space of path (bytes)            | `120137519104`                                     |
| `used`               | Used disk space of path (bytes)             | `106067390464`                                    |
| `free`               | Free disk space of path (bytes)             | `14070128640`                                    |
| `available`          | Available disk space of path (bytes)        | `13807984640`                                   |
| `indexing_date`      | Indexing date                               | `2017-11-30T08:38:24.458789`                          |

diskover creates the following fields for 'crawlstat' doc type:

|         Field        |                Description                  |                    Example                  |
|----------------------|---------------------------------------------|---------------------------------------------|
| `path`               | Rootpath crawled (keyword)                  | `"/tmp/dir1"`                            |
| `state`              | State of crawl: running, finished_crawl, finished_dircalc     | `"running"`                              |
| `crawl_time`         | Elapsed time of crawl (seconds)             | `86.539`                                 |
| `indexing_date`      | Indexing date                               | `2017-11-30T08:38:24.458789`             |

diskover creates the following fields for 'worker' doc type:

|         Field        |                Description                  |                    Example                  |
|----------------------|---------------------------------------------|---------------------------------------------|
| `worker_name`        | Worker bot name (hostname.pid)              | `shirosai-MBP.32690`                     |
| `dircount`           | Number of directories processed             | `9999`                                   |
| `filecount`          | Number of files processed                   | `9999`                                   |
| `bulk_time`          | Elapsed time to bulk add to ES (seconds)    | `0.044`                                   |
| `crawl_time`         | Elapsed time to crawl items (seconds)       | `0.005`                                  |
| `indexing_date`      | Indexing date                               | `2017-11-30T08:38:24.458789`             |

**Note: All date fields are stored as UTC time in Elasticsearch. diskover-web displays dates in UTC, Kibana displays dates using your local timezone.**

## Filehash

In order to speed up crawl times, a MD5 hash for each file is made from combining the field values `filesize+last_modified` and hashing that string, rather than the contents of the file. If the index was built using `-f` or `--filehashsizeonly` then just the filesize field is used for the filehash. This is the first pass of three pass detection that diskover uses for finding [duplicate files](https://github.com/shirosaidev/diskover/wiki/Duplicate-files-\(dupes\)).

## View all ES indices and their info

`curl http://localhost:9200/_cat/indices?v`

## Get total number of file docs in ES index

`curl 'http://localhost:9200/diskover-indexname/_count?q=type:file'` (for ES7 diskover Enterprise)

`curl 'http://localhost:9200/diskover-indexname/_count?q=_type:file'` (for ES5 diskover community)

## Get total number of directory docs in ES index

`curl 'http://localhost:9200/diskover-indexname/_count?q=type:directory'` (for ES7 diskover Enterprise)

`curl 'http://localhost:9200/diskover-indexname/_count?q=_type:directory'` (for ES5 diskover community)

## Delete all diskover indices (CAREFUL!)

`curl -XDELETE 'http://localhost:9200/diskover-*?pretty'`

To delete a single index using user auth

`curl -XDELETE 'http://elastic:changeme@localhost:9200/diskover-2020-04-02?pretty'`