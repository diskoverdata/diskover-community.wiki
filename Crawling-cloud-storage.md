If you want to crawl S3 or Azure storage you will need to crawl using a storage gateway such as 

https://github.com/s3fs-fuse/s3fs-fuse

https://aws.amazon.com/storagegateway/

https://github.com/Azure/azure-storage-fuse

https://docs.microsoft.com/en-us/azure/storage/blobs/storage-how-to-mount-container-linux

The s3 inventory feature of diskover enterprise is from importing s3 exported csv files using diskover. For crawling cloud storage you will need to use some gateway software like fuse, etc.