# Diskover v2 Usage

## Building indices

```sh
python3 diskover.py -i diskover-<indexname> <tree_dir>
```

* Multiple directory trees (tree_dir) can be set to index multiple top paths into single index.
* Index name requires diskover- prefix. Recommended index name `diskover-<mountname>-<datetime>`.

## Add additional directory tree to existing index

```sh
python3 diskover.py -i diskover-<indexname> -a <tree_dir>
```

## Find duplicate files (dupes) in existing index

Check that you have the config file in _~/.config/diskover-dupes-finder/config.yaml_, if not, copy from default config folder in _configs/diskover-dupes-finder/config.yaml_.

```sh
python3 diskover-dupes-finder.py diskover-<indexname>
```

Config settings:
* hash _mode_ either xxhash or md5
* file _extensions_ you want to hash
* _minsize_ and _maxsize_ of files to hash
* additional ES query _otherquery_ when searching in index for what files to hash