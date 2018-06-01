# Worker bot auto tagging

* pattern dictionaries for diskover bots to use when auto-tagging, values are case-sensitive

* can include wildcard for ext, name or path like tmp* or TMP*

* patterns are matched and applied in order of list, so patterns that match at end will overwrite tags for patterns that matched previously

* pattern keys are an AND operation, so ext, path, times must match if supplied, you can set to 0 for times and [] (empty list) for name, ext, path if you don't want to include those in pattern matching