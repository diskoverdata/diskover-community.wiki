diskover includes a socket server and will listen by default on port 9999 TCP for remote commands (json). Settings can be changed in the diskover.cfg file. diskover-web uses this socket server for sending/receiving messages from diskover.

## How to use

### start socket listener
`$ sudo python diskover.py --listen`

### start socket listener in debug mode
`$ sudo python diskover.py --listen --debug`

### socket command examples

nc (netcat) example:

`echo -n '{"action": "crawl", "path": "/Users/shirosai/Library", "index": "diskover-test", "adaptivebatch": "True"}' | nc 127.0.0.1 9999`

curl example:

`curl -X POST -d '{"action": "crawl", "path": "/Users/shirosai/Library", "index": "diskover-test", "adaptivebatch": "True"}' 127.0.0.1:9999`

find and tag duplicate files in index:

`{"action": "finddupes", "index": "diskover-2017.04.22"}`

find hotdirs calculating change percents from prev. index2:

`{"action": "hotdirs", "index": "diskover-2017.04.22", "index2": "diskover-2017.04.15"}`

crawl directory using adaptive batch and save to index:

`{"action": "crawl", "path": "/Users/cp", "index": "diskover-2017.10.06", "adaptivebatch": "True"}`

crawl directory (recursive) using batchsize of 25 and save to default index (in diskover.cfg):

`{"action": "crawl", "path": "/Users/cp/Downloads", "batchsize": "25"}`

reindex directory (non-recursive) and update default index:

`{"action": "reindex", "path": "/Users/cp/Downloads"}`

reindex directory and all subdirs (recursive) and update default index:

`{"action": "reindex", "path": "/Users/cp/Documents", "recursive": "true"}`