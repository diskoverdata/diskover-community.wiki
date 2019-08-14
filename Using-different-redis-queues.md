If you have more than 1 diskover.py master running and you want it to use different queues in redis, you can change the queue names in the diskover.cfg (redis section), you could also create multiple cfgs and start diskover.py with a diff config loading that has those queues if you want to separate.
diskover.cfg gets loaded by first if there is an env var called **DISKOVER_CONFIG** which points to it and then 2nd is the same directory diskover.py is in.

diskover.py relies on the status of these queues to determine how a job is doing (are bots finished processing jobs?), when to start dir calcs, etc…. if there is 1 bad diskover.py running and you had multiple running, it could cause all of them not to finish if they were all sharing the same default queue names.

## How do bots determine which queues to listen on?

When bots start they also use those determining factors for diskover config (is there an env var set?) for which config to read and for which queues to listen on.

## What if a bot gets "stuck" ?
if you are only using the default redis queue names and only running 1 diskover.py treewalker, it’s okay to only use the default queue names. If a bot gets “stuck” it shouldn’t take out all the other bots.

if a bot did get stuck though for some reason and was hanging and in redis rq had a job it was supposedly still working on, diskover.py would wait for it to be term’d or timed out. There is a job timeout control in diskover.cfg (redis section)