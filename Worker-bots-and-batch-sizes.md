# Worker Bots

Worker bots are started by running `python diskover_worker_bot.py`. To see cli options for worker bots use -h. When diskover first starts crawling it looks at top-level directories in rootdir and creates a thread for each directory. Each directory is walked any any directories (and it's files) are added into the queue. Worker bots consume these directory jobs in the queue and will scan the directory and all its files meta and bulk load the data into ES index after scraping the meta.

At the end of crawling worker bots also help with calculating directory sizes and updating ES index directory docs filesize and items fields.

Worker bots can be added during crawl to help with the queue. They will remain running after crawl finishes unless you use the -b (burst mode) flag.

In the diskover directory is a bash script `diskover-bot-launcher.sh` to start, list, and kill workers. Settings are at the top of the file and see cli options with -h.

**If running with verbose or normal logging, worker log files can get quite large when using diskover-bot-launcher.sh. You can use -q (quiet) to not output to log files.**

# Batch sizes

Batch size -b flag or directory count is the number of directories that are sent to each worker while diskover is crawling. Increasing or decreasing batch size depending on your file tree can help you get faster crawl times. There is also adaptive batch using -a which auto adjusts batch size during crawl.