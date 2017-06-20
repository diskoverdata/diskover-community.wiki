![kibana-screenshot](https://github.com/shirosaidev/diskover/blob/master/docs/kibana-dashboard-dupes-screenshot.png?raw=True)

If you run `diskover.py` using the `--tagdupes` flag, files which are duplicates (based on same [filehash](https://github.com/shirosaidev/diskover/wiki/Elasticsearch#filehash) field) will have their `is_dupe` field set to `true`. Default for `is_dupe` is `false`.