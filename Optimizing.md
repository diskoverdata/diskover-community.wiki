There are several things you can do to make sure diskover and diskover-web are running as fast as possible.

* You can optimize your index size using the diskover.cfg and adjusting the shards and replicas options. Default is 5 shards and 1 replica, but you could adjust based on number of nodes and your index size to get faster performance and smaller indices. You might want to lower the number of replicas and shards since there is no upside of having them on a 1 node setup. This way you save on memory and cpu by not doing unneccessary work.

https://www.elastic.co/guide/en/elasticsearch/guide/current/overallocation.html

https://www.elastic.co/guide/en/elasticsearch/guide/current/replica-shards.html


* Increasing the Java heap (memory) size if you have a lot of memory for Elasticsearch will also help out with diskover and diskover-web. Half of your memory up to 30GB could help.

https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html


* Adjust es disk settings for faster indexing performance

https://www.elastic.co/guide/en/elasticsearch/guide/current/indexing-performance.html


* Setting Elasticsearch bulk size for your environment in the diskover.cfg. When crawling diskover uses this to determine how large it should allow it's file/directory meta lists before bulk indexing to Elasticsearch and emptying the lists.

https://www.elastic.co/guide/en/elasticsearch/guide/current/bulk.html


* Mount options can also help performance of crawls, here are a few to try for optimizing for read only nfs. Since we are running on local network and just grabbing meta we can use udp and keep the read sizes low to reduce overhead.

`-o ro,udp,proto=udp,noatime,nodiratime,rsize=1024,dsize=1024,vers=3,rdirplus,nosuid,nodev`


* Setting max ES connections in diskover.cfg. Increase this if crawling using a lot of cores to increase the amount of connections left open to ES while crawling.

* Distributing the crawl to multiple computers can also significantly reduce crawling times if indexing a very large storage server. GNU parallel can help with this to distribute crawls over ssh. In the diskover root directory is diskover-mp.sh, a shell script to help run multi-proc parallel jobs on a single machine. A separate crawl is performed for each sub directory (maxdepth 1) under the -d rootdir directory.