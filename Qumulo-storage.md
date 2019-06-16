**THIS FEATURES HAS BEEN REMOVED SINCE V1.5.0-RC30, PLEASE USE NORMAL CRAWL METHOD**

# diskover + Qumulo

Install Python qumulo-api module to allow diskover to use the Qumulo storage api

`pip install qumulo-api`

**Python 2.7. is only supported, no Python 3 module**

Edit diskover.cfg qumulo section (see diskover.cfg.sample) for your environment (uncomment and set cluster, api_user, api_password)

Run diskover using the `--qumulo` cli option which will use the Qumulo api instead of nfs/cifs mount to crawl the tree and fetch metadata.

Indices are required to be named `diskover_qumulo-<indexname>` when using --qumulo.

Example to start crawl:

`python diskover.py -i diskover_qumulo-index1 -d /rootdir --qumulo -a`

**Qumulo api does not support access time so that has been removed from indices created with --qumulo. Added is creation_time field.**