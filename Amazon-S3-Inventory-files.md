To import an Amazon S3 inventory file with diskover run:

`python diskover.py -i diskover-s3-indexname -a --s3 /path/to/inventoryfile1.csv.gz`

Multiple inventory files can be imported at same time by separating with space. **Files are required to be gzipped csv (csv.gz extension)**. You do not need to extract it ahead of time, diskover will read in the compressed file.

