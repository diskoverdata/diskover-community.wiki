# diskover + Qumulo

Install Python qumulo-api module to allow diskover to use the Qumulo storage api

`pip install qumulo-api`

**Python 2.7. is only supported, no Python 3 module**

Edit diskover.cfg qumulo section for your environment (uncomment cluster, api_user, api_password)

`[qumulo]`
`; Qumulo host`
`;cluster = 172.16.129.10`
`; Qumulo api user`
`;api_user = admin`
`; Qumulo api password`
`;api_password = admin`

Run diskover using the `--qumulo` cli option which will use the Qumulo api instead of nfs/cifs mount to crawl the tree and fetch metadata.

Indices are required to be named `diskover-qumulo-indexname` when using --qumulo.

**Qumulo api does not support access time so that has been removed from indices created with --qumulo. Added is creation_time field.**