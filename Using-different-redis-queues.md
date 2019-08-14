If you have more than 1 diskover.py master running and you want it to use different queues in redis, you can change the queue names in the diskover.cfg (redis section), you could also create multiple cfgs and start diskover.py with a diff config loading that has those queues if you want to separate.
diskover.cfg gets loaded by first if there is an env var called **DISKOVER_CONFIG** which points to it and then 2nd is the same directory diskover.py is in.

diskover.py relies on the status of these queues to determine how a job is doing (are bots finished processing jobs?), when to start dir calcs, etc…. if there is 1 bad diskover.py running and you had multiple running, it could cause all of them not to finish if they were all sharing the same default queue names.

When bots start they also use those determining factors for diskover config (is there an env var set?) for which config to read and for which queues to listen on.