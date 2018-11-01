# Worker Bots

Worker bots are started by running `python diskover_worker_bot.py`. Worker bots can be run from any host on the network to create your own "bot net" as long as it can connect to Redis and ES (settings in diskover.cfg) and have the same nfs/cifs mountpoint as rootdir (-d path) used by diskover.py crawler/job dispatcher.

To see cli options for worker bots use -h.

**If you are going to run worker bots on hosts other than localhost (ES/Redis host), you will need to edit redis config file (usually located in /etc/redis/redis.conf) and set protected-mode to no (default is yes).**

When diskover.py first starts crawling it starts walking the tree from top-level directory rootdir (-d /path) down. Any directory (and it's files) are enqueued into Redis. Worker bots consume these directory jobs in the queue and will crawl the directory and all its file's meta and bulk load the data into ES index after scraping the meta.

At the end of crawling worker bots also help with calculating directory sizes and updating ES index directory docs filesize and items fields.

Worker bots can be added during crawl to help with the queue. They will remain running after crawl finishes unless you use the -b (burst mode) flag.

In the diskover directory is a bash script `diskover-bot-launcher.sh` to start, list, and kill workers. Settings are at the top of the file and see cli options with -h.

# Batch sizes

Batch size -b flag is the number of directories that are sent to each worker while diskover is crawling. Increasing or decreasing batch size depending on your file tree can help you get faster crawl times. If you find that workers are idle, try to reduce the batch size, if the queue size is very large you could increase or add more workers. There is also adaptive batch using -a which auto adjusts the batch size during crawl (recommended). If most of your directories have tons of files in them, setting batch size to lower could help to keep bots busier and the queue more full. Adaptive batch settings can be found in diskover.cfg.

# Monitoring worker bots

The best way to monitor worker bots is to use `rq info` or `rq-dashboard`. Install and usage instructions can be found on http://python-rq.org/docs/monitoring/ .

# Stuck / idle workers in RQ/Redis

Workers can become stuck/idle from cold shutdowns (SIGKILL), instead of warm shutdown (SIGINT or SIGTERM), and show up in rqinfo/rqdashboard. They will _**eventually**_ expire but if you want to flush them change into the directory where diskover is and run `./diskover-bot-launcher.sh -R` or `python killredisconn.py`. To force remove clients from Redis run `./diskover-bot-launcher.sh -f` or `python killredisconn.py -f` .

If workers are still showing in rqinfo and rq-dashboard, kill/clear any failed jobs in rq-dashboard and run

`redis-cli flushall`

# Troubleshooting crawl/worker bots

If bots are stuck see above for steps to remove bots from Redis.

Looking in RQ queues for any Python stack trace errors can sometimes help to see why jobs are failing.

To flush out any jobs in `diskover_crawl` and `failed` rq queues run:

`rq empty failed && rq empty diskover_crawl`

By default worker bot logs are turned off (set to False in diskover.cfg). **Turning on will slow down the crawl** but could be used for debugging workers during crawl. Also running diskover with verbose or debug flags can help with troubleshooting any crawl issues.
