For the index pattern use `diskover-*` (click advanced options and set `index pattern id` to `diskover-*` as well). For time filter field name you can set `I don't want to use the time filter` or you could also use `modified_time` or `indexing_date` as your timestamp if you want to filter using time ranges in Kibana. This could be useful if you didn't run the crawl using an old `-m` modified file time, or want to see time ranges easier.

## diskover dashboards

![kibana-screenshot](https://github.com/shirosaidev/diskover/blob/master/docs/kibana-dashboardlight-screenshot.png?raw=True)

To use the diskover dashboards, import the saved objects file `export.json` into Kibana for the dashboard visualizations. In Kibana go to `Management > Saved Objects > Import`.

If nothing is showing in the dashboard, go to `Management > Index Patterns > diskover-*` and then hit the `refresh icon`.

**If you see any errors/warnings on the dashboards after importing, you may need to import a few times to clear those up.**

## Kibana scripted field

This is used for combining the fields `filename` with `path_parent` to create a `fullpath` field which is used by diskover dashboards. To create the scripted field, go to the management tab in Kibana and click the diskover-* index pattern. Then click the scripted fields tab and click add scripted field. The name should be `fullpath` and language `painless`, set type and format to `string`. In the script box enter in `doc['path_parent'].value + '/' + doc['filename'].value` and then save the field.

## Kibana Field Formatting

This will help make the dashboard easier to read like in the screenshot for filesize and dates. In Kibana go to `Management > Index Patterns > diskover-*`. In the `Fields tab` click the `edit icon` under controls column for `filesize` field. Change the format to `bytes` and click `Update Field`. For `access_time, modified_time, and change_time`, edit the fields and change the format to `date` and set the format pattern to `MM-DD-YYYY, HH:mm` and click `Update Field`.

## Kibana Search Filters

Once you have imported the `export.json` into Kibana, in Kibana's `Discover` page click `open`. There will be a few saved searches in there to help you filter for old files and find duplicate files.

Here are some filter examples:

* `last_modified:[now-5y TO now-3M]` filters files that haven't been modified in over 3 months and less than 5 years
* `last_modified:[now-5y TO now-6M] AND last_access:[now-5y TO now-6M]` filters files that haven't been modified or accessed in over 6 months and less than 5 years
* `last_modified:[now-5y TO now-1y] AND last_access:[now-5y TO now-1y]` filters files that haven't been modified or access in over 1 year and less than 5 years
* `extension:(jpg OR gif OR png OR tif OR tiff OR dpx OR exr OR psd OR bmp OR tga)` filters for image files
* `extension:(aif OR iff OR m3u OR m4a OR mid OR mp3 OR mpa OR wav OR wma)` filters for audio files
* `extension:(asf OR avi OR flv OR m4v OR mov OR mp4 OR mpg OR rm OR vob OR wmv)` filters for video files
* `extension:(cache OR tmp OR temp OR bak OR old)` filters for temp files
* `extension:(7z OR deb OR gz OR pkg OR rar OR rpm OR tar OR zip OR zipx)` filters for compressed files
* `filename:img*.dpx` filters for image sequence img001.dpx, img002.dpx, im003.dpx, etc.
* `dupe_md5:(NOT "")` filters for duplicate files
