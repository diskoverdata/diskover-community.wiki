This is a really good guide and I recommend reading this first to understand Elasticsearch and how to set up a cluster https://thoughts.t37.net/designing-the-perfect-elasticsearch-cluster-the-almost-definitive-guide-e614eabc1a87.

There are several things you can do to make sure diskover and diskover-web are running as fast as possible.

* You will ideally want to run it on as many virtual cores that you can throw at it (20-40) so you can run many bots to help with the crawl. diskover itself is not memory intensive, but Elasticsearch (ES) and Redis like memory, so 8-32gb would be ideal. You will want to put the ES data/logs on as fast storage as you have attached to the vm, ssd/nvme/etc. The more files/dirs you are crawling, the more bots you will want to run. Bare min I would run it on would be 4gb mem and 4 cpu core, which would let you run about 8-10 bots.

* If you can run it on bare-metal with ssd raid or nvme that is the preferred option for diskover and Elasticsearch. If not, try to give your VM maybe 20-40 cores and at least 8-16 GB memory so you can run many worker bots and increase the size of Java heap memory for ES (half of your mem up to 30GB).

* Different network storage mount types can also really affect crawl speeds. Smb/cifs v1 is not recommended as it is very slow to crawl. Use smb/cifs v2 or v3 or ideally nfs. Ideally you will run the diskover processes as close to the storage as possible such as in docker directly running on the storage or using the diskover tcp client to send data to diskover socket server acting as a proxy. Most people run using nfs v3 and that usually works well. Set your nfs mount options to read-only (ro), don't set access times with noatime,nodiratime. Experiment with rdirplus and nordirplus (READDIRPLUS) nfs mount options to see which one performs better in your env.

* You can optimize your index size using the diskover.cfg and adjusting the shards and replicas options. Default is 5 shards and 1 replica, but you could adjust based on number of nodes and your index size to get faster performance and smaller indices. You might want to lower the number of replicas and shards since there is no upside of having them on a 1 node setup. This way you save on memory and cpu by not doing unnecessary work. If you have a single ES node, setting shards to 1 and replicas to 0 is recommended.

* ES recommends 20-40GB per shard per index, so if you have 50GB indices split them into at least 2 shards on 2 es hosts.

https://www.elastic.co/guide/en/elasticsearch/guide/current/overallocation.html

https://www.elastic.co/guide/en/elasticsearch/guide/current/replica-shards.html


* Increasing the Java heap (memory) size if you have a lot of memory for Elasticsearch will also help out with diskover and diskover-web. Half of your memory, up to 30GB for the heap size could help.

https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html

* Increase index buffer size and turn on memory lock (no swap) in elasticsearch.yml:

indices.memory.index_buffer_size: 20%

bootstrap.memory_lock: true

* Adjust ES disk settings for faster indexing performance

https://www.elastic.co/guide/en/elasticsearch/guide/current/indexing-performance.html


* Setting Elasticsearch bulk size for your environment in the diskover.cfg.

https://www.elastic.co/guide/en/elasticsearch/guide/current/bulk.html

* Setting max ES connections in diskover.cfg. Sets the amount of connections left open to ES while crawling.

* Running as many bots as your have cores or double the amount of cores can help with lowering crawl times. Distributing the crawl to multiple computers can also significantly reduce crawling times if indexing a very large storage server.

* Some good information about optimizing and checking for any Redis issues:

https://redis.io/topics/latencys

https://scalegrid.io/blog/6-crucial-redis-monitoring-metrics/

* Installing x-pack for Elasticsearch monitoring in Kibana, good to see ES cpu/mem/indexing rate/etc performance metrics during crawl and diskover-web usage:

https://www.elastic.co/products/x-pack

* Good article for tuning ES for faster indexing during crawl:

https://qbox.io/blog/maximize-guide-elasticsearch-indexing-performance-part-2

* Redis optimizing for best performance from worker bot queues:

https://github.com/shirosaidev/diskover/wiki/Redis

* Tuning adaptive batch sizes and setting a larger chunk and scroll sizes in diskover.cfg can greatly increase crawl and dir calc performance on very large indices.