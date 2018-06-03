To get worker bots to auto-tag, run diskover using the -A or --autotag cli arg.

* pattern dictionaries are stored in two lists (one for files, one for dirs) in diskover.cfg "autotag" section (see diskover.cfg.sample) for diskover bots to use when auto-tagging, values are case-sensitive

* can include wildcard for ext, name or path like tmp* or TMP* or *tmp or *TMP* etc

* patterns are matched and applied in order of list, so patterns that match at end will overwrite tags for patterns that matched previously

* pattern keys are an AND operation, so ext, path, times must match if supplied, you can set to 0 for times and [] (empty list) for name, ext, path if you don't want to include those in pattern matching

Below are some examples of patterns which will set "delete" tag and "autotag" custom tag for temporary/cache files and directories which have modified AND change times >90 days AND contain the directory names "Application Support" OR "Containers" in their full path names, directory names which have the words "templates" or "Templates" are excluded (this is for wildcard `*temp*` and `*Temp*`):

`files = [{"name": [], "name_exclude": [], "ext": ["tmp*", "TMP*", "temp*", "TEMP*", "cache*", "CACHE*"], "path": ["*/Application Support/*", "*/Containers/*"], "path_exclude": [], "mtime": 90, "atime": 0, "ctime": 90, "tag": "delete", "tag_custom": "autotag"}]`

`dirs = [{"name": ["*tmp*", "*TMP*", "*temp*", "*TEMP*", "*Temp*", "*cache*", "*CACHE*", "*Cache*"], "name_exclude": ["*templates*", "*Templates*"], "path": ["*/Application Support/*", "*/Containers/*"], "path_exclude": [], "mtime": 90, "atime": 0, "ctime": 90, "tag": "delete", "tag_custom": "autotag"}]`
