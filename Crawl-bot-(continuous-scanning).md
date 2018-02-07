diskover includes a "crawl-bot" that will scan for directory changes (mtime) in an existing index and continuously update the index with any directories and their files which have changed. Settings can be adjusted in the diskover.cfg file.

## How to use

### start crawl-bot
`$ sudo python diskover.py -i diskover-2017.12.14 -B`

### start crawl-bot and update directory sizes when changes detected
`$ sudo python diskover.py -i diskover-2017.12.14 -B -S`