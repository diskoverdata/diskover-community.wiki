To optimize your Elasticsearch diskover indices after crawling and directory size calcs are finished, you can use the cli option -O (--optimizeindex) or a shell script is included to run through all of them and run forcemerge (optimize) to remove any deleted docs in the index, etc to help reduce the size of each index.

`sh optimize_indices.sh ESHOST [ESUSER] [ESPASSWORD]`

If you only have 1 ES node, setting shards to 1 and replicas to 0 in diskover.cfg will reduce index size.

Below are some useful Elasticsearch gudies for further reducing index size when ageing your indices

* https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-shrink-index.html
* https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-forcemerge.html