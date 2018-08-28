To optimize your Elasticsearch diskover indices after crawling and directory size calcs are finished, you can use the cli option -O (--optimizeindex) or a shell script is included to run through all of them and run forcemerge (optimize) to remove any deleted docs in the index, etc to help reduce the size of each index.

`sh optimize_indices.sh ESHOST [ESUSER] [ESPASSWORD]`