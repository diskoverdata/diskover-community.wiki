To optimize your Elasticsearch diskover indices after crawling and directory size calcs are finished, you can use the cli option -O (--optimizeindex) or a shell script is included to run through all of them and run forcemerge (optimize) to remove any deleted docs in the index, etc to help reduce the size of each index.

`sh optimize_indices.sh ESHOST [ESUSER] [ESPASSWORD]`

If you only have 1 ES node, setting shards to 1 and replicas to 0 in diskover.cfg will reduce index size.

If you don't care about worker docs (worker crawl stats), you could also run diskover with `--noworkerdocs`, which will reduce the index size, especially for very large indexes.

Below are some useful Elasticsearch gudies for further reducing index size when ageing your indices

* https://www.elastic.co/guide/en/elasticsearch/reference/5.6/indices-shrink-index.html
* https://www.elastic.co/guide/en/elasticsearch/reference/5.6/indices-forcemerge.html