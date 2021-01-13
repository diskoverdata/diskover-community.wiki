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
