diskover includes a "crawl-bot" that will scan for directory changes (mtime) in an existing index and continuously update the index with any directories and their files which have changed. Settings can be adjusted in the diskover.cfg file.

## How to use

### start worker bots (as many as you want) for crawl-bot
`$ python diskover_worker_bot.py`

### start main crawl-bot scanner and job dispatcher
`$ python diskover.py -i diskover-2017.12.14 -B`