**Continuous scanning is an advanced feature only found in diskover v1 enterprise https://diskoverspace.com**

** ***Experimental, buggy*** **

diskover includes a a crawl bot continuous scanning mode that will scan for directory changes (mtime) in an existing index and continuously update the index with any directories which files have changed. Settings can be adjusted in the diskover.cfg file. Every 1 hour crawlbot will grab a new directory list from ES with any new additions (updated mtimes) and also add a new diskusage doc. This time is adjustable in crawlbot section in config.

## How to use

### start worker bots (as many as you want) for crawl-bot
`$ python diskover_worker_bot.py`

### start main crawl-bot scanner and job dispatcher using an existing index
`$ python diskover.py -i diskover-index --crawlbot`