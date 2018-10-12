The tree walk client can run directly on the storage using Python 2 or 3 with no extra python dependencies from pip. If you are finding nfs/cifs crawls slow or queue at 0 a lot or many bots idle a lot of the time, this might help.

First you need to start the diskover dispatcher in socket server mode (proxy) for the tree walk client to communicate with and send batches of directory listings (pickle).

`python diskover.py -i diskover-indexname -d /mnt/isilon -a -L --debug`

And now to start the tree walk client on your storage locally

Usage: diskover-treewalk-client.py TCP_IP TCP_PORT BATCH_SIZE ROOTDIR_LOCAL ROOTDIR_REMOTE

`python diskover-treewalk-client.py socketserverip 9998 10 /ifs/data /mnt/isilon`

ROOTDIR_LOCAL is the local directory path on the storage that you want to tree walk from.
ROOTDIR_REMOTE is the mount that the crawl bots see to the same directory on storage as ROOTDIR_LOCAL, this path replaces ROOTDIR_LOCAL by the client before sending to diskover proxy so bots can locate that path on their end.

Experiment with the batch size to get the best queue fill rate in Redis and best optimization of the tcp connection. The client sends 4 simultaneous tcp streams (threads) of pickle data to the diskover proxy.