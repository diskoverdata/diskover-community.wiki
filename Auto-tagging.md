To get worker bots to auto-tag, run diskover using the -A or --autotag cli arg.

* Pattern dictionaries are stored in two lists (one for files, one for dirs) in diskover.cfg "autotag" section (see diskover.cfg.sample) for diskover bots to use when auto-tagging, values are case-sensitive.

* You can include wildcard for ext, name or path like `tmp*` or `TMP*` or `*tmp` or `*TMP*` etc (wildcard can be at beginning, end or beginning and end)

* You can have as many patterns as you want in each `files` and `dirs` lists (in between the []). Once a file/dir matches a pattern it's tags are set and no more patterns are checked against the file/dir.

* Pattern keys are an **AND** operation, so name, ext, path, etc must match if supplied, you can set to 0 for times and [] (empty list) for name, ext, path, etc if you don't want to include those in pattern matching.

**Restart worker bots anytime you make changes to diskover.cfg**

## Example patterns

Set tag to "delete" and custom tag to "autotag" for temporary/cache files and directories which have modified AND change times >90 days AND contain the directory names "Application Support" OR "Containers" in their full path names, directory names which have the words "templates" or "Templates" are excluded (this is for wildcard `*temp*` and `*Temp*`):

`files = [{"name": [], "name_exclude": [], "ext": ["tmp*", "TMP*", "temp*", "TEMP*", "cache*", "CACHE*"], "path": ["*/Application Support/*", "*/Containers/*"], "path_exclude": [], "mtime": 90, "atime": 0, "ctime": 90, "tag": "delete", "tag_custom": "autotag"}]`

`dirs = [{"name": ["*tmp*", "*TMP*", "*temp*", "*TEMP*", "*Temp*", "*cache*", "*CACHE*", "*Cache*"], "name_exclude": ["*templates*", "*Templates*"], "path": ["*/Application Support/*", "*/Containers/*"], "path_exclude": [], "mtime": 90, "atime": 0, "ctime": 90, "tag": "delete", "tag_custom": "autotag"}]`

Tag all files with mtime (modified time) and ctime (change time) > 180 days with the "archive" tag and "autotag" custom tag:

`files = [{"name": [], "name_exclude": [], "ext": [], "path": [], "path_exclude": [], "mtime": 180, "atime": 0, "ctime": 180, "tag": "archive", "tag_custom": "autotag"}]`

## diskover enterprise

diskover enterprise allows up to 3 custom tags, replace "tag_custom" with "tag_custom1", "tag_custom2", or "tag_custom3".

## Using json files

You can also specify a file name with json, example `files = autotag.files.json` in diskover.cfg.