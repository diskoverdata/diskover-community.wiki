## Graphs

To create graphs you need to install [X-Pack](https://www.elastic.co/guide/en/x-pack/5.6/installing-xpack.html). After X-Pack is installed, edit `diskover.cfg` for http auth credentials since X-Pack adds http auth to Elasticsearch and Kibana.

## Dupes graph

![kibana-screenshot](https://github.com/shirosaidev/diskover/blob/master/docs/kibana-graph-dupes-screenshot.png?raw=True)

* index pattern: `diskover-*`
* verticies field source #1: `filehash` set to `50 max terms per hop`
* verticies field source #2: `inode` set to `50 max terms per hop`
* verticies field source #3: `path_parent` set to `50 max terms per hop`
* settings: uncheck `Significant links` and set `Certainty to 1`
* search filter: `hardlinks: 1 AND is_dupe: true`

## Hardlinks graph

![kibana-screenshot](https://github.com/shirosaidev/diskover/blob/master/docs/kibana-graph-hardlinks-screenshot.png?raw=True)

* index pattern: `diskover-*`
* verticies field source #1: `path_parent` set to `50 max terms per hop`
* verticies field source #2: `inode` set to `50 max terms per hop`
* settings: uncheck `Significant links` and set `Certainty to 1`
* search filter: `hardlinks: >1`