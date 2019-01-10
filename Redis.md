## Optimizations

Below are some recommended changes and settings to make redis work well with diskover

https://www.techandme.se/performance-tips-for-redis-cache-server/

The most important ones are setting:

* `somaxconn` to `65535`
* `vm.overcommit_memory` to `1`
* `/sys/kernel/mm/transparent_hugepage/enabled` to `never`

If you are running redis and diskover and bots all on the same host, you could also switch to using unix socket for redis which will provide performance gain. See above url for how to and also check diskover.cfg.sample for required setting in redis section.

To use rqinfo and rqdashboard with unix socket:

```
rqinfo --url unix:///tmp/redis.sock
```
