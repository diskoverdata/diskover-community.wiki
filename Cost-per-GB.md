**Cost per GB is an advanced feature only found in diskover enterprise https://diskoverspace.com**

To get worker bots to store cost per GB in file and directory docs, run diskover using the -G or --costpergb cli arg.

* Pattern dictionaries are stored in two lists (one for paths, one for times) in diskover.cfg "storagecost" section (see diskover.cfg.sample) for diskover bots to use when setting costs, values are case-sensitive.

* You can include wildcard for paths like `*/tmp/*` or `*/TMP/*` or `*/tmp` etc. (wildcard can be at beginning or end or beginning and end)

* You can have as many patterns as you want in each `paths` and `times` lists (in between the []). Once a file/dir matches a pattern it's costpergb is set and no more patterns are checked against the file/dir.

* Pattern keys are an **AND** operation, so mtime, etc must match if supplied, you can set to 0 for times if you don't want to include those in pattern matching.

## Example patterns

Set cost per gb to 0.05 cents for paths which contain the directory names "Cache" OR "cache" in their full path names:

`paths = [{"path": ["*/Cache/*", "*/cache/*"], "path_exclude": [], "costpergb": 0.05}]`

Set cost per gb to 0.02 cents for all files/dirs with mtime (modified time) and ctime (change time) > 180 days with:

`times = [{"mtime": 180, "atime": 0, "ctime": 180, "costpergb": 0.02}]`

## Using json files

You can also specify a file name with json, example `paths = storagecost.paths.json` in diskover.cfg.
