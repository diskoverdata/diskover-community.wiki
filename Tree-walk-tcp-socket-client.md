The tree walk client can run directly on the storage using Python 2 or 3 with no extra python dependencies from pip. If you are finding nfs/cifs crawls slow or queue at 0 a lot or many bots idle a lot of the time, this might help.

First copy the files from **treewalk_client** directory to your storage server. There should be two files, diskover-treewalk-client.py and scandir.py.

Next, start the diskover dispatcher in socket server mode (proxy) for the tree walk client to communicate with and send batches of directory listings (pickle).

`python diskover.py -i diskover-indexname -d /mnt/isilon -a -L --debug`

And now to start the tree walk client on your storage locally

### CLI options

```
usage: diskover-treewalk-client.py [-h] -p HOST [-P PORT] [-b BATCH_SIZE]
                                   [-n NUM_CONNECTIONS] [-t TREEWALK_METHOD]
                                   -r ROOTDIR_LOCAL -R ROOTDIR_REMOTE
                                   [--metaspiderthreads NUM_SPIDERS]
                                   [--lsthreads NUM_LS_THREADS] [-V]

optional arguments:
  -h, --help            show this help message and exit
  -p HOST, --proxyhost HOST
                        Hostname or IP of diskover proxy socket server
  -P PORT, --port PORT  Port for diskover proxy socket server (default: 9998)
  -b BATCH_SIZE, --batchsize BATCH_SIZE
                        Batchsize (num of directories) to send to diskover
                        proxy (default: 50)
  -n NUM_CONNECTIONS, --numconn NUM_CONNECTIONS
                        Number of tcp connections to use (default: 5)
  -t TREEWALK_METHOD, --twmethod TREEWALK_METHOD
                        Tree walk method to use. Options are: oswalk, scandir,
                        lswalk, lsthreaded, metaspider (default: scandir)
  -r ROOTDIR_LOCAL, --rootdirlocal ROOTDIR_LOCAL
                        Local path on storage to crawl from
  -R ROOTDIR_REMOTE, --rootdirremote ROOTDIR_REMOTE
                        Mount point directory for diskover and bots that is
                        same location as rootdirlocal
  --metaspiderthreads NUM_SPIDERS
                        Number of threads for metaspider treewalk method
                        (default: 8)
  --lsthreads NUM_LS_THREADS
                        Number of threads for lsthreaded treewalk method
                        (default: 8)
  -V, --version         Prints version and exits
```

### Example

`python diskover-treewalk-client.py -p 192.168.2.3 -r /ifs/data -R /mnt/isilon`

**host** and **port** are the ip or hostname and port (default 9998) of the diskover socket server.

**num_connections** is the number of threads to open for sending tcp streams to diskover socket server. Make sure to open as many or more socket connections in diskover.cfg in socket section for maxconnections.

**treewalk_method** can be one of **oswalk**, **scandir**, **ls**, **lsthreaded** or **metaspider**. scandir, ls or lsthreaded might be faster than oswalk so try one of those if oswalk is not tree walking fast enough. lsthreaded threads are adjustable at the top of the client script by setting NUM_LS_THREADS. Metaspider method will collect all meta data locally and send it over to diskover proxy which then sends it to the bots to process. This eliminates the bots from doing meta stat calls over nfs/cifs which could help to index very large storage systems. Spider threads are adjustable at the top of the client script by setting NUM_SPIDERS.

**rootdir_local** is the local directory path on the storage that you want to tree walk from.
**rootdir_remote** is the mount that the crawl bots see to the same directory on storage as **rootdir_local**, this path replaces **rootdir_local** by the client before sending to diskover proxy so bots can locate that path on their end. Set this to the same path (-d path) as used when starting diskover.py proxy.

Experiment with the batch size to get the best queue fill rate in Redis and best optimization of the tcp connection. The client sends up to num_connections simultaneous tcp streams of pickle data to the diskover proxy.

Using less than 50 batch size (number of directories), depending on how many files are in each directory, can have a negative impact on performance since more packets with less data are being sent. If most of your directories have tons of files in them, setting batch size to lower could help to keep bots busier and the queue more full.