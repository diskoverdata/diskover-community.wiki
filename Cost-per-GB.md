To get worker bots to store cost per GB in file and directory docs, run diskover using the -G or --costpergb cli arg.

* Pattern dictionaries are stored in two lists (one for paths, one for dates) in diskover.cfg "storagecosts" section (see diskover.cfg.sample) for diskover bots to use when setting costs, values are case-sensitive.

* You can include wildcard for paths like `*/tmp/*` or `*/TMP/*` or `*/tmp` etc.

* You can have as many patterns as you want in each `paths` and `dates` lists (in between the []). Once a file/dir matches a pattern it's costpergb is set and no more patterns are checked against the file/dir.

* Pattern keys are an **AND** operation, so mtime, etc must match if supplied, you can set to 0 for times if you don't want to include those in pattern matching.

## Example patterns

Set cost per gb to 0.05 cents for cache paths which have modified AND change times >90 days AND contain the directory names "Cache" OR "cache" in their full path names:

`paths = [{"path": ["*/Cache/*", "*/cache/*"], "path_exclude": [], "costpergb": 0.05}]`

Set cost per gb to 0.02 for all files/dirs with mtime (modified time) and ctime (change time) > 180 days with:

`dates = [{"mtime": 180, "atime": 0, "ctime": 180, "costpergb": 0.02"}]`
