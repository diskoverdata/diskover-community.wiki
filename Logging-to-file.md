To run diskover in the background and send it's output to a log file:

`python diskover.py ... >> /var/log/diskover-$(date +%Y-%m-%d).log 2>&1 &`

Bots can log to a file using BOTLOG variable in diskover-bot-launcher.sh. Set to a file such as BOTLOG=/var/log/workerbot-$(date +%Y-%m-%d).log. By default it is blank BOTLOG= which causes output to go to /dev/null.