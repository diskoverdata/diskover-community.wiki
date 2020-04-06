It is recommended to install Redis RQ Dashboard `rq-dashboard` web ui and using `rq info` for monitoring diskover Redis queues (RQ) to keep an eye on bot utilization and running/failed tasks.

See the below urls to learn more and for install instructions.

https://python-rq.org/docs/monitoring/

https://github.com/nvie/rq-dashboard

If you get an address not available error message, try specifying -u:

`rq info -u redis://<redis ip>:6379`

To auto refresh rq info:

`rq info -i 2`