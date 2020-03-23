To use the "heatmap", "hotdirs" and change % feature of diskover-web for showing directories and files which have changed between indices, you need to run `diskover.py` using `-H` or `--hotdirs` cli option on two completed indices (crawl finished). This will find hot dirs by calculating change percents from index2 (prev index) and update change_percent fields in index (newest/latest index).

`diskover.py -i diskover-index1 -H diskover-index2`

Another option is to compare (diff) two indexes for different files and create a csv with the different files and their filesize, mtime, ctime and atime.

This could be useful to see what was deleted since last index or what new files were added. It could also be used to compare different directory tree scan indices in different sites running different Elasticsearch (ES) hosts. It prints out the diffs and creates a csv.

`diskover_filediffs.py -i diskover-index1 -I diskover-index2 -d /path --eshost1 localhost`
