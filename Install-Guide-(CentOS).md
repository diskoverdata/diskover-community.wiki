1. Install CentOS 7.6
2. Disable SELINUX
<code>
vi /etc/sysconfig/selinux
change SELINUX to disabled
reboot now
</code>
3. Install wget & git
<code>
yum -y install wget git
</code>
4. Update Server
<code>
yum -y update
</code>
5. Install Java
<code>
**upload lastest version to home directory
yum localinstall -y jdk-8u141-linux-x64.rpm
</code>
6. Install PHP
<code>
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
yum install php70w php70w-opcache composer
</code>
7. Install Elastic Search
<code>
** Only currently support version 5.x
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.12.rpm
yum localinstall -y elasticsearch-5.3.0.rpm
**Set JVM Configuration
vi /etc/elasticsearch/jvm.options
-Xms8g <-should be no more than 50% of Memory
-Xmx8g <-should be no more than 50% of Memory
**Set Firewall rules
firewall-cmd --add-port=9200/tcp --permanent
**Update /etc/elasticsearch/elasticsearch.yml
path.data: *SSD path* /cache/elasticsearch/data
path.logs: *SSD path* /cache/elasticsearch/logs
bootstrap.memory_lock: true  *** uncomment
# The indexing buffer is used to store newly indexed documents. When it fills up, the documents in the buffer
# are written to a segment on disk. It is divided between all shards on the node.
indices.memory.index_buffer_size: 20%
systemctl daemon-reload
systemctl enable elasticsearch.service
systemctl start elasticsearch.service
</code>
8. Install Kibana
<code>
wget https://artifacts.elastic.co/downloads/kibana/kibana-5.6.12-x86_64.rpm
sudo rpm --install kibana-5.3.0-x86_64.rpm
vi /etc/kibana/kibana.yml
**Uncomment and set the following lines:
server.port: 5601
server.host: "<host ip>"
elasticsearch.url: "http://localhost:9200"
**Set Firewall rules
firewall-cmd --add-port=5601/tcp
firewall-cmd --add-port=5601/tcp --permanent
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable kibana.service
sudo systemctl start kibana.service
</code>
9, Install Python Tools
<code>
###yum groupinstall -y "development tools"
###yum install -y zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel expat-devel
yum install python36 python36-devel
curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
python36 get-pip.py
</code>
10. Install Diskover
<code>
cd /opt
git clone https://github.com/shirosaidev/diskover.git
cd diskover
pip3 install -r requirements.txt
</code>
11. Install Diskover-Web
<code>
cd /opt
git clone https://github.com/shirosaidev/diskover-web.git
cd diskover-web/
curl -s http://getcomposer.org/installer | php
php composer.phar install --no-dev
composer install
firewall-cmd --add-port=8000/tcp
firewall-cmd --add-port=8000/tcp --permanent
ln -s dashboard.php index.php
cd /etc/systemd/system
vi diskoverweb.service
[Unit]
After=network.service
[Service]
ExecStart=/usr/local/bin/diskoverweb.sh &>> /var/log/diskoverweb.log
[Install]
WantedBy=default.target
vi /usr/local/bin/diskoverweb.sh
#!/bin/bash
cd /opt/diskover-web/public
/usr/bin/php -S <host ip>:8000 &>> /var/log/diskover.log
chmod +x /usr/local/bin/diskoverweb.sh
systemctl daemon-reload
systemctl enable diskoverweb.service
</code>
12. Update sysctl.conf
<code>
vm.overcommit_memory = 1
net.core.somaxconn=1024
</code>
13. Add service to disable Transparent Huge Files (slows down redis)
<code>
vi /etc/systemd/system/disable-transparent-huge-pages.service
[Unit]
Description=Disable Transparent Huge Pages
[Service]
Type=oneshot
ExecStart=/usr/bin/sh -c "/usr/bin/echo 'never' | tee /sys/kernel/mm/transparent_hugepage/enabled"
ExecStart=/usr/bin/sh -c "/usr/bin/echo 'never' | tee /sys/kernel/mm/transparent_hugepage/defrag"
[Install]
WantedBy=multi-user.target
systemctl enable disable-transparent-huge-pages
systemctl start disable-transparent-huge-pages
systemctl status disable-transparent-huge-pages
</code>
14. update redis cache
<code>
yum install -y redis
vi /etc/redis.conf
# dir /var/lib/redis
dir /cache/redis
chown redis:redis /cache/redis
systemctl enable redis
systemctl start redis
</code>
15. Run an Index Scan
<code>
cd to path you wish to scan
python /root/diskover/diskover.py
</code>
16. Navigate to Kibana Dashboard
<code>
http://<host ip>:5601
</code>
17. Navigate to Discover-Web
<code>
http://<host ip>:8000
</code>
18. Delete all old indexes
<code>
curl -XDELETE http://localhost:9200/diskover-*?pretty
</code>
19. Other tools
<code>
https://github.com/alseambusher/crontab-ui
curl -sL https://rpm.nodesource.com/setup_11.x | bash -
npm install -g crontab-ui
crontab-ui
HOST=0.0.0.0 PORT=9000 crontab-ui
https://python-rq.org/docs/monitoring/
rq-dashboard
firewall-cmd --add-port=9181/tcp
firewall-cmd --add-port=9181/tcp --permanent
</code>
