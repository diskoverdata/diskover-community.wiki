To calculate directory sizes/items in an existing index (after crawl finishes) and update the directory docs, run

`sudo python diskover.py -i diskover-2017.12.14 -S`

This will not remove any existing tags and will help to improve performance for analytics pages in discover-web.

**Since v1.5.0, diskover calculates directory sizes/item counts during crawl.**

If running parallel crawls, you can calculate the rootdir's size and item counts after parallel crawls finish using the -c flag

`python diskover.py -i diskover-indexname -c -d /path/to/rootdir`