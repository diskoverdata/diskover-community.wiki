Incremental indexing can be achieved using the -m --mtime diskover.py cli arg. First create a base index with all the files:

`python diskover.py -i diskover-index-<date> -d /rootpath -a`

Then create a new index with just changes (modified files) since the previous index 7 days ago:

`python diskover.py -i diskover-index-<date> -d /rootpath -a -m -7`

-m -7 will only index files which have been modified in the last 7 days.