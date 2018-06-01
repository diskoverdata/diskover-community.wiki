# Worker bot auto tagging

To get worker bots to auto-tag, run diskover using the -A or --autotag cli arg.

* pattern dictionaries are stored in two lists (one for files, one for dirs) in diskover.cfg "autotag" section (see diskover.cfg.sample) for diskover bots to use when auto-tagging, values are case-sensitive

* can include wildcard for ext, name or path like tmp* or TMP*

* patterns are matched and applied in order of list, so patterns that match at end will overwrite tags for patterns that matched previously

* pattern keys are an AND operation, so ext, path, times must match if supplied, you can set to 0 for times and [] (empty list) for name, ext, path if you don't want to include those in pattern matching