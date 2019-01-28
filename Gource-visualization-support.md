You can download and find out more about gource on the website [http://gource.io/](http://gource.io/). For instructions on how to use gource including keyboard shortcuts, visit [https://github.com/acaudwell/Gource/wiki](https://github.com/acaudwell/Gource/wiki)

## diskover flags

There are two types of diskover output for gource using the diskover flags `--gourcert` or `--gourcemt`.

`--gourcert` is for realtime streaming data to visualize a crawl (index time/worker name/file)

`--gourcemt` is for outputting to a log file for gource to show file modifications over time (modification time/user/file)

## diskover-gource.sh

diskover uses a helper shell script `diskover-gource.sh` to process elasticsearch data for gource.

To see a list of options runs `sh diskover-gource.sh -h`.

## How to use

Check gource is in path by running `which gource`. If not in path create a symlink in /usr/local/bin/ to gource binary.

### realtime crawl
`$ python diskover.py --gourcert -i diskover-2017.06.21 | sh diskover-gource.sh -r`

### file modified time
`$ python diskover.py --gourcemt -i diskover-2017.06.21 > diskover_gource.log`

`$ sh diskover-gource.sh -m diskover_gource.log`

## Speed up crawl rate
To change the relative speed of the crawling, decrease the maxfilelag setting in diskover.cfg to for example 0.01 and also change to same value in diskover-gource.sh. Default is 0.1.

If the video rendering is sluggish, change resolution in diskover-gource.sh to 1280x720. Default is 1920x1080.

## Running gource on a different machine

### Option 1 (recommended)
On the machine with gource, you need to download diskover (git clone or download), python 2.7.x or 3.6.x installed with the elasticsearch 5 python module and all other python dependencies in requirements.txt (install with pip).

If you are running Windows 10, it has the ability to run bash scripts (to run diskover-gource.sh and gource) using Windows subsystem for linux (wsl).

https://www.howtogeek.com/261591/how-to-create-and-run-bash-shell-scripts-on-windows-10/

https://www.howtogeek.com/261575/how-to-run-graphical-linux-desktop-applications-from-windows-10s-bash-shell/

### Option 2
Or on your Windows 10 box if you don't want to install python, you could redirect ssh stdout to a pipe (you will need to install an ssh client on windows 10, I have not tested this)

`ssh user@diskovervm '( python diskover.py --gourcert -i diskover-indexname )' | sh diskover-gource.sh -r`

https://www.howtogeek.com/336775/how-to-enable-and-use-windows-10s-built-in-ssh-commands/

### Option 3
If you are running diskover in docker with no ssh you could redirect the output to a log file on mounted network share and then mount that same share on windows machine (untested):

in bash on windows machine:

`$ tail -f /mnt/somedir/diskover_gource.log | sh diskover-gource.sh -r`

in bash on diskover docker container:

`$ python diskover.py --gourcert -i diskover-indexname > /mnt/somedir/diskover_gource.log`