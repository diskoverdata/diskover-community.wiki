Run on each node (for example stornode1, stornode2) in storage cluster:
`python diskover_storage_agent.py -l 0.0.0.0 -p 9999 -c 5 -r /ifs/data /mnt/isilon`

in python import diskover_agent.py module:

```
>>> import diskover_agent
>>> c = diskover_agent.AgentConnection(hosts=['stornode1', 'stornode2'])
>>> c.get_dir_list('/mnt/isilon/somedir')
('/mnt/isilon/somedir', ['subdir1', 'subdir2'], ['file1.ext', 'file2.ext', 'file3.ext'])
>>> c.get_last_host()
stornode1
>>> c.get_last_response_time()
0.0326
```