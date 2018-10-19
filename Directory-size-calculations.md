How do directory size/items calculations work?

At the end of the crawl, all ES directory doc paths are collected and an ES query is performed to find all file/directory docs in and under that directory (recursive). All the file's sizes are added together and the directory doc's filesize and items count fields (items, items_files, items_subdirs) are updated.

If you are indexing many directories, you may want to use the `--dircalcsgen` cli argument to help speed up dir calcs.