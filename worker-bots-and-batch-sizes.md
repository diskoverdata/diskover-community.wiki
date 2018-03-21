# Worker Bots

Worker bots are started by running `python diskover_worker_bot.py`. To see cli options for worker bots use -h. When diskover first starts crawling it looks at top-level directory in rootdir and creates a thread for each directory. Each directory is walked any any directories and it's files are added into the queue. Worker bots consume these directory jobs in the queue and will scan the directory and all its files meta and bulk load the data into ES index after scraping the meta.

At the end of crawling worker bots also help with calculating directory sizes and updating ES index directory docs filesize and items fields.

# Batch sizes

Batch size -b flag or directory count is the number of directories that are sent to each worker while diskover is crawling. Increasing or decreasing batch size depending on your file tree can help you get faster crawl times. There is also adaptive batch using -a which auto adjusts batch size during crawl.