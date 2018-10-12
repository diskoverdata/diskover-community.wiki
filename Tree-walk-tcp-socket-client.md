The tree walk client can run directly on the storage using Python 2 or 3 with no extra python dependencies from pip. If you are finding nfs/cifs crawls slow or queue at 0 a lot or many bots idle a lot of the time, this might help.

First copy the files from **treewalk_client** directory to your storage server. There should be two files, diskover-treewalk-client.py and scandir.py.

Next, start the diskover dispatcher in socket server mode (proxy) for the tree walk client to communicate with and send batches of directory listings (pickle).

`python diskover.py -i diskover-indexname -d /mnt/isilon -a -L --debug`

And now to start the tree walk client on your storage locally

`Usage: diskover-treewalk-client.py TCP_IP TCP_PORT BATCH_SIZE THREADS TREEWALK_METHOD ROOTDIR_LOCAL ROOTDIR_REMOTE`

`python diskover-treewalk-client.py 192.168.2.3 9998 10 4 oswalk /ifs/data /mnt/isilon`

THREADS is the number of threads to open for sending tcp streams to diskover socket server. Make sure to open as many or more socket connections in diskover.cfg in socket section for maxconnections.

TREEWALK_METHOD can be one of **oswalk**, **scandir** or **ls**. scandir and ls might be faster than oswalk so try one of those if oswalk is not tree walking fast enough. * **_ls has bugs so avoid using it for now_** *

ROOTDIR_LOCAL is the local directory path on the storage that you want to tree walk from.
ROOTDIR_REMOTE is the mount that the crawl bots see to the same directory on storage as ROOTDIR_LOCAL, this path replaces ROOTDIR_LOCAL by the client before sending to diskover proxy so bots can locate that path on their end.

Experiment with the batch size to get the best queue fill rate in Redis and best optimization of the tcp connection. The client sends up to THREADS simultaneous tcp streams of pickle data to the diskover proxy.