# Worker Bots

Worker bots are started by running `python diskover_worker_bot.py`. Worker bots can be run from any host on the network to create your own "bot net" as long as it can connect to Redis and ES (settings in diskover.cfg) and have the same nfs/cifs mountpoint as rootdir (-d path) used by diskover.py crawler/job dispatcher.

To see cli options for worker bots use -h, or see the [cli options](https://github.com/shirosaidev/diskover/wiki/CLI-options) wiki page.

**If you are going to run worker bots on hosts other than localhost (ES/Redis host), you will need to edit redis config file (usually located in /etc/redis/redis.conf) and set protected-mode to no (default is yes).**

When diskover.py first starts crawling it starts walking the tree from top-level directory rootdir (-d /path) down. Any directory (and it's files) are enqueued into Redis. Worker bots consume these directory jobs in the queue and will crawl the directory and all its file's meta and bulk load the data into ES index after scraping the meta.

At the end of crawling worker bots also help with calculating directory sizes and updating ES index directory docs filesize and items fields.

Worker bots can be added during crawl to help with the queue. They will remain running after crawl finishes unless you use the -b (burst mode) flag.

In the diskover directory is a bash script `diskover-bot-launcher.sh` to start, list, and kill workers. Settings are at the top of the file and see cli options with -h. **Edit this file and check the paths are set correct at the top of the file to the same version of Python that you will be running diskover.py with, they need to be the same or you could run into issues.**

Running multiple worker bots (a good start is around cpu cores x 2) will help speed up crawls and consume the queue faster.

# Batch sizes

Batch size -b flag is the number of directories that are sent to each worker while diskover is crawling. Increasing or decreasing batch size depending on your file tree can help you get faster crawl times. If you find that workers are idle, try to reduce the batch size, if the queue size is very large you could increase or add more workers. There is also adaptive batch using -a which auto adjusts the batch size during crawl (recommended). If most of your directories have tons of files in them, setting batch size to lower could help to keep bots busier and the queue more full. Adaptive batch settings can be found in diskover.cfg.

# Worker bots are idle

If you are crawling and worker bots appear to be idle or a single worker bot is busy working away collecting meta data for tons of files in a single directory, you may want to enable worker bot file meta distribution, which will break up the large file lists for an individual directory and share the tasks for collecting the file meta amongst the bots. To do this, run diskover using --splitfiles and --splitfilesnum. Setting the the min. number of files too low required for file split could cause a decrease in crawl time performance.

Also to help keep bots busy you could use the cli options --chunkfiles and --chunkfilesnum which will send chunks of file lists to bots for very large directories being scanned by the diskover.py tree walk threads.

Adjusting adaptive batch sizes to have a lower start batch size in diskover config can also help to keep bots more busy or forcing a lower number of directories per batch using -b and not using -a (adaptive batch).

Try these diskover.py cli options if your bots are idle and you are crawling a huge dir tree:

`-a --splitfiles --splitfilesnum 1000 --chunkfiles --chunkfilesnum 100`

and set in your diskover.cfg "adaptivebatch" section (restart bots after to re-read config)

```
[adaptivebatch]
; adaptive batch settings when using -a (intelligent crawling)
; batchsize (numbers of dirs) to start at
startsize = 1 
; maximum size of batch
maxsize = 50
; when adjusting batch size use this for +/- (increases when queue is 0, decreases when > 0)
stepsize = 1
; max number of files in batch, above is ignored if file limit reached (default 50000)
maxfiles = 10000
```

# Setting up redis for best performance
https://github.com/shirosaidev/diskover/wiki/Redis

# Monitoring worker bots

The best way to monitor worker bots is to use `rq info` or `rq-dashboard`. Install and usage instructions can be found on http://python-rq.org/docs/monitoring/ .

# Zombie idle workers in RQ/Redis

Workers can become idle zombies from cold shutdowns (SIGKILL), instead of warm shutdown (SIGINT or SIGTERM), and show up in rqinfo/rqdashboard. They will _**eventually**_ expire but if you want to flush them change into the directory where diskover is and run `./diskover-bot-launcher.sh -R` or `python killredisconn.py`.

If workers are still showing in rqinfo and rq-dashboard, kill/clear any failed jobs in rq-dashboard and run

`redis-cli flushall`

# Troubleshooting crawl/worker bots

If bots are stuck or `rq info` is not showing the correct number of bots, see above for steps to remove/flush bots from Redis.

Looking in RQ failed queue for any Python stack trace errors can help to see why jobs are failing.

To flush out any jobs in diskover rq queues run:

`rq empty failed diskover_crawl diskover diskover_calcdir`