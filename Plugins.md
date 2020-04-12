# Creating Plugins for diskover

Adding additional meta data for each file to a diskover ES index during a crawl is easy with the built-in plugin system. Example you could add text data extraction such as movie or image meta data (examples below) or full or partial content indexing of pdf, doc, etc. files using an additional python module like [textract](https://github.com/deanmalmgren/textract).

diskover plugins are located in the `plugins/` directory. To create a new plugin, create a new directory in plugins with the name of the plugin you want to create. Example `md5sum`. In this directory, create a file called `__init__.py` which contains the python code for the plugin.

Two functions named `add_mappings` and `add_meta` are required in the plugin. See below for example. `add_meta` **can only contain file or directory mapping** so you will need to write a **separate plugin for `file` and `directory` doctype**.

**diskover Enterprise handles plugins slightly differently. [Read more](#diskover-enterprise-plugin-differences) to find out what's changed.**

To list all plugins, run `diskover.py --listplugins`.

**When adding new plugins or changing plugin code, you need to restart the bot workers to load in the new plugins.**

Example plugins for file doc type using subprocess:

Video meta data file plugin using ffprobe:

```
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""diskover ffprobe to json plugin - This is an example plugin
for diskover file system crawler. It adds extra
meta data (video format, stream info) to diskover index.
Example meta data added https://gist.github.com/nrk/2286511
See README.md or https://github.com/shirosaidev/diskover
for more information.
"""

import subprocess
import json
import os


def get_video_meta(file_path):
    """Returns json with stream and video format info for file
    using subprocess and ffprobe command
    """
    ffprobe = "/usr/local/bin/ffprobe"
    cmd = [ffprobe, '-v', 'quiet', '-print_format', 'json', '-show_format', '-show_streams', file_path]
    output_json = json.loads(subprocess.check_output(cmd))
    return output_json


def add_mappings(mappings):
    """Returns a dict with additional es mappings"""
    mappings['mappings']['file']['properties'].update({
        'video_meta_format': {
            'type': "object"
        },
        'video_meta_streams': {
            'type': "nested"
        }
    })
    return mappings


def add_meta(file_path):
    """Returns a dict with additional file meta data"""
    extension = os.path.splitext(os.path.basename(file_path))[1][1:].lower()
    if extension not in ('avi','mov','wmv','mp4','flv'):
        return {}
    video_json = get_video_meta(file_path)
    meta = {"video_meta_format": video_json['format'],
            "video_meta_streams": video_json['streams']}
    return meta
```

Video meta data file plugin using pymediainfo/MediaInfo:

```
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""diskover pymediainfo plugin - This is an example plugin
for diskover file system crawler. It adds extra
video meta data using pymediainfo (a wrapper around the 
MediaInfo library) to diskover index.
https://github.com/sbraz/pymediainfo
https://mediaarea.net/en/MediaInfo
See README.md or https://github.com/shirosaidev/diskover
for more information.
"""

from pymediainfo import MediaInfo


def get_video_meta(file_path):
    """Returns video meta for file using pymediainfo"""
    media_info = MediaInfo.parse(file_path)
    for track in media_info.tracks:
        if track.track_type == 'Video':
            video_meta = track.to_data()
    return video_meta


def add_mappings(mappings):
    """Returns a dict with additional es mappings"""
    mappings['mappings']['file']['properties'].update({
        'video_media_info': {
            'type': "object"
        }
    })
    return mappings


def add_meta(file_path):
    """Returns a dict with additional file meta data"""
    extension = os.path.splitext(os.path.basename(file_path))[1][1:].lower()
    if extension not in ('avi','mov','qt','mp4','flv'):
        return {}
    video_meta = get_video_meta(file_path)
    meta = {"video_media_info": video_meta}
    return meta
```

MD5 file plugin example:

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


## diskover Enterprise plugin differences

Separate plugins for directory and file doc types are no longer required, a single plugin can handle both.

1) An additional function "for_type" is required in each plugin py module. If the plugin is only for files, use ('file'), if it's for directories use ('directory'), if for both use ('file', 'directory')

```
def for_type(doc_type):
    if doc_type in ('file'):
        return True
    return False
```

2) The "add_mapping" function does not require "file" or "directory" doc types and just uses "_doc"

Example
```
def add_mappings(mappings):
    """Returns a dict with additional es mappings"""
    mappings['mappings']['_doc']['properties'].update({
        'md5_checksum': {
            'type': "keyword"
        }
    })
    return mappings
```