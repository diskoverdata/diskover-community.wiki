# Creating Plugins for diskover

diskover plugins are located in the `plugins/` directory. To create a new plugin, create a new directory in plugins with the name of the plugin you want to create. Example `md5sum`. In this directory, create a file called `__init__.py` which contains the python code for the plugin.

Two functions named `add_mappings` and `add_meta` are required in the plugin. See below for example. `add_meta` **can only contain file or directory mapping** so you will need to write a **separate plugin for `file` and `directory` doctype**.

To list all plugins, run `diskover.py --listplugins`.

**When adding new plugins or changing plugin code, you need to restart the bot workers to load in the new plugins.**

Example plugin for file doc type using subprocess:

```
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""diskover md5 checksum plugin - This is an example plugin
for diskover file system crawler. It adds extra
meta data (md5 checksum of each file) to diskover index.
See README.md or https://github.com/shirosaidev/diskover
for more information.
"""

import subprocess


def get_md5(file_path):
    """Returns a string with md5 checksum of file
    using subprocess and md5 command
    """
    md5 = "/sbin/md5"
    cmd = [md5, '-q', file_path]
    output = subprocess.Popen(cmd, stdout=subprocess.PIPE,
                              stderr=subprocess.PIPE).communicate()[0]
    for line in output.splitlines():
        checksum = line.decode('utf-8')
    return checksum


def add_mappings(mappings):
    """Returns a dict with additional es mappings"""
    mappings['mappings']['file']['properties'].update({
        'md5_checksum': {
            'type': "keyword"
        }
    })
    return mappings


def add_meta(file_path):
    """Returns a dict with additional file meta data"""
    md5 = get_md5(file_path)
    meta = {"md5_checksum": md5}
    return meta
```

## Note

** **This is just an example plugin, it is far more efficient to run diskover.py --finddupes after a crawl has ran to find duplicate files based on md5 checksums. Also, using subprocess for every file instead of using Python library or ctypes module can slow down crawl significantly.** **

Example plugin for file doc type to add field for disk usage size:

```
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""diskover file disk usage size plugin - This is an example plugin
for diskover file system crawler. It adds extra
meta data (disk usage size of each file) to diskover index.
See README.md or https://github.com/shirosaidev/diskover
for more information.
"""

import os
import platform


def get_du_size(file_path):
    """Returns an int with disk usage size (in bytes)
    of file using os.lstat
    """
    if ['BSD', 'Darwin'] in platform.system():
        blocksize = 4096
    elif platform.system() == 'Linux':
        blocksize = 512
    else:
        blocksize = st.st_blksize
    st = os.lstat(file_path)
    du = st.st_blocks * blocksize
    return du


def add_mappings(mappings):
    """Returns a dict with additional es mappings"""
    mappings['mappings']['file']['properties'].update({
        'diskusage': {
            'type': "keyword"
        }
    })
    return mappings


def add_meta(file_path):
    """Returns a dict with additional file meta data"""
    du = get_du_size(file_path)
    meta = {"diskusage": du}
    return meta
```


## Directories

To create a plugin that will add additional meta data for directories, in add_mappings function change

mappings['mappings']['file']['properties']

to

mappings['mappings']['directory']['properties']

Example plugin for directory doc type using subprocess:

```
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""diskover unix permissions plugin - This is an example plugin
for diskover file system crawler. It grabs unix standard and
extended permissions (ACL) for directories and adds to
to diskover index.
See README.md or https://github.com/shirosaidev/diskover
for more information.
"""

import subprocess


def get_unix_perms(file_path):
    """Returns a string with unix permissions of directory
    using subprocess and ls command
    """
    ls = "/bin/ls"
    cmd = [ls, '-edl', file_path]
    output = subprocess.Popen(cmd, stdout=subprocess.PIPE,
                              stderr=subprocess.PIPE).communicate()[0]
    linenum = 1
    unixperms_arr = []
    for line in output.splitlines():
        if linenum == 1:
            unixperms_arr.append(line.split()[0])
        elif linenum == 2:
            unixperms_arr.append(line)
        else:
            pass
        linenum += 1
    unixperms = ''
    for perm in unixperms_arr:
        unixperms += perm.decode('utf-8')
    return unixperms


def add_mappings(mappings):
    """Returns a dict with additional es mappings"""
    mappings['mappings']['directory']['properties'].update({
        'unix_perms': {
            'type': "keyword"
        }
    })
    return mappings


def add_meta(file_path):
    """Returns a dict with additional directory meta data"""
    unixperms = get_unix_perms(file_path)
    meta = {"unix_perms": unixperms}
    return meta
```

## Note

** **This is just an example plugin, it is more efficient and faster to crawl when using python libraries/modules to get directory permissions, etc rather than using subprocess** **