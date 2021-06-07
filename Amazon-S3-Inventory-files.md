**S3 Inventory importing is an advanced feature only found in diskover v1 enterprise https://diskoverspace.com**

To import an [Amazon S3 inventory](https://docs.aws.amazon.com/AmazonS3/latest/dev/storage-inventory.html) file with diskover run:

`python diskover.py -i diskover_s3-indexname --s3 /path/to/inventoryfile1.csv.gz`

Multiple inventory files can be imported at same time by separating with space. **Files are required to be gzipped csv (csv.gz extension)**. You do not need to extract it ahead of time, diskover will read in the compressed file.

Index names are required to be `diskover_s3-<indexname>`

You can set the number of worker threads for inventory file importing with `--s3threads`, default is 8.

Additional Elasticsearch fields are added to index mapping for S3 indices:

* s3_bucket
* s3_key
* s3_etag
* s3_storage_class
* s3_multipart_upload
* s3_replication_status
* s3_encryption_status

Set your S3 inventory to export using CSV and check all extra fields for export.
