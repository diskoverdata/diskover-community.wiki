Before troubleshooting, it's important to understand how diskover sends jobs to worker bots. diskover.py does the tree walking using multiple threads to go down the directory tree, as it reaches the set batch size (number of directory items, -b or -a), it enqueues those directories and their file lists to redis rq as new tasks. The worker bots take those directory batch jobs and start collecting all the meta data for those directories and their files. The worker bots also upload this meta data into Elasticsearch. After they process all the directories in the batch, they mark the rq task as complete and wait for the next available task in the queue.

First, verify your diskover and ES host have been tuned based on recommendations in these wiki pages:

https://github.com/shirosaidev/diskover/wiki/Installation-Guide
https://github.com/shirosaidev/diskover/wiki/Hardware-Requirements-and-Optimizing
https://github.com/shirosaidev/diskover/wiki/Redis
https://github.com/shirosaidev/diskover/wiki/Worker-bots-and-batch-sizes
https://github.com/shirosaidev/diskover/wiki/Crawl-speed-and-benchmarks

If you are having issues with crawling please follow these below steps to help troubleshoot.

### Monitoring rq queues and worker bots
Use rq info and rq-dashboard to monitor diskover crawl queues and worker bots
https://github.com/shirosaidev/diskover/wiki/Monitoring-diskover-queues

If you see failed tasks, use rq-dashboard to see the python task errors

### Python version
Check you are using the same version of Python (ideally Python 3.x) for both diskover.py and worker bots. If you are starting multiple bots with `diskover-bot-launcher.sh` (which you should be), check the top of the script has the correct path to the version of Python you are using with diskover.py. If you are just using "python", check that path with `which python` and version with `python -V`. Running different versions of Python can cause issues.

### Number of worker bots
Running a very high number of bots does not necessarily translate to faster crawl times. Ideally start with the number of bots equal to 2x your diskover host cpu core count. So if your host running diskover has 16 cpu cores, run 32 bots. When you start a crawl, if your redis rq crawl queues are getting very back logged, increase the number of worker bots, say to 40 or 64. If bots are idle, that is an indication that diskover.py tree walker/crawler can not fill the queue fast enough (fill rate) with new directory batch jobs for the number of bots running. Bots can also be run on multiple hosts, so keep this in mind as your start to scale up if you need more bots to take down queues with many tasks.

### Empty queues/ idle worker bots
If your rq crawl queue is consistently at 0 and bots are idle a lot, this is usually an issue with diskover.py not being able to get directory info fast enough over your network mount (nfs/cifs/etc). This could be very affected by how fast your network link is, link latency, storage disk performance, storage meta cache performance, storage io/cpu times, storage latency, etc, etc. Many factors could affect this.

If you can, crawl direct or over nfs using options ro,noatime,nodiratime (read-only, don't set access times) as this usually yields best performance. You can try to adjust the diskover.py -T cli arg which changes the tree walk threads, default is cpu cores x 2.

Occasionally if diskover hits directories with many files in them when tree walking, the queue can get empty like this and make it appear as if the crawl has froze. Check that bots are busy running with rq info or rq-dashboard. Using adaptive batch -a cli arg is recommended to help auto adjust batch sizes. You may need to adjust in diskover config the range of the adaptive batch sizes and max files for your env if you have directories with many files in them or use a set batch size with -b and don't use -a (adaptive batch). You could also try using cli args -splitfiles and --splitfilesnum which will split meta collecting of files amongst bots for directories with many files and/or using --chunkfiles and --chunkfilesnum which will send chunks of directory lists to the worker bots to keep them busier when diskover.py tree walk is scanning large directories.

For really large directory trees which contain directories with tons of files, You could also run a parallel crawl, see the [example script](https://github.com/shirosaidev/diskover/blob/master/scripts/parallel_crawl.sh) for running multiple diskover.py processes.

### Debug mode
Running diskover in verbose -v or debug --debug and capturing output to a log file could also help to identify what is causing any type of freeze/hang during a crawl. **It is not recommended to run always in verbose or debug mode as it can slow down the crawl, use only for troubleshooting**. 

Example:

`python diskover.py -i diskover-index1 -d /crawldir -a --debug > /logdir/diskover1output.log 2>&1`

To help further identify what might be causing issues, run bots manually in foreground in debug logging mode using `python diskover_worker_bot.py -l DEBUG > /logdir/bot1output.log 2>&1` to log and see their output to help troubleshoot issues. If you want to turn on bot logging using the diskover-bot-launcher.sh script, edit at the top of diskover-bot-launcher.sh script `BOTLOG=` line to enable logging and redirect bot output to log files. Running both diskover.py and the bots in debug logging mode and capturing the logs, should help to identify where diskover could be getting stuck indexing.

### Crawl freezes/hangs
If your crawl is freezing/hung for some reason after an extended period of time and all bots seem idle, stop the crawl with ctrl+c or kill command. After stopping the diskover.py process, stop all worker bots using `diskover-bot-launcher.sh -k`. You may need to run that a couple times to fully kill the bots. Check there is no bots listed in rq info or rq-dashboard. If there are still running bots, kill them using `kill` and verify they are all killed with `ps`. If they are persistently showing in redis rq, try to force them out using `diskover-bot-launcher.sh -R`. Once you have all the bots not showing in rq, you can clear the rq tasks using `rq empty <queue name>` command. After, try to start the crawl again in verbose or debug mode.

### Performance
Using `top` or `htop` is a good way to verify how well the crawl is performing. diskover.py and worker bot processes should be using a fair amount of cpu, if Elasticsearch is also on the same host, you will see high cpu usage for it as well. If cpu usage seems very low during a crawl, verify you have done all the optimizations/tuning (see wiki links above).
