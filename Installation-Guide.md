For a detailed install guide for docker, please see https://engineerworkshop.com/2020/02/04/how-to-monitor-disk-usage-and-growth-with-diskover/ .

**You will need an app auth token to run diskover community edition, create an account at https://diskoverspace.com/diskover/ to get your auth token. You can learn more about the auth token on the [wiki](https://github.com/shirosaidev/diskover/wiki/Auth-token).**

Below is an install guide for diskover and diskover-web. It is written for CentOS but could also be used as a rough-guide for how to install on Ubuntu or other Linux distros. The main requirements are:
* Python 3.5+
* Elasticsearch 5.x (diskover Enterprise requires ES 7.x)
* Redis 4.x
* PHP 7 + PHP-FPM (fastcgi) (for diskover-web)
* Nginx or Apache (for diskover-web)

**disabling SELinux and using software firewall are optional and not required to run diskover**

For further information on hardware requirements and optimzing, see https://github.com/shirosaidev/diskover/wiki/Hardware-Requirements-and-Optimizing

For troubleshooting crawls after install, see https://github.com/shirosaidev/diskover/wiki/Troubleshooting


## Installation How-to - diskover

1. Install CentOS 7.x
2. Disable SELINUX (optional, not required to run diskover, if you use selinux you will need to adjust the selinux policies to allow diskover to run)
```
vi /etc/sysconfig/selinux
change SELINUX to disabled
reboot now
```
3. Install wget & git
```
yum -y install wget git
```
4. Update Server
```
yum -y update
```
5. Install Java 8 JDK (Oracle or OpenJDK) (req. for ES)
* https://tecadmin.net/install-java-8-on-centos-rhel-and-fedora/
* https://www.liquidweb.com/kb/install-java-8-on-centos-7/
* https://www.digitalocean.com/community/tutorials/how-to-install-java-on-centos-and-fedora

6. Install ElasticSearch 5.x (for Enterprise, install ES 7.x)
```
** diskover community edition only currently supports version 5.x
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.16.rpm
yum localinstall -y elasticsearch-5.6.16.rpm
**Set JVM Configuration
vi /etc/elasticsearch/jvm.options
-Xms8g <-should be no more than 50% of Memory, up to 31g max
-Xmx8g <-should be no more than 50% of Memory, up to 31g max
**Set Firewall rules
firewall-cmd --add-port=9200/tcp --permanent
**Update /etc/elasticsearch/elasticsearch.yml
path.data: *SSD path or other fast disk* /cache/elasticsearch/data
path.logs: *SSD path or other fast disk* /cache/elasticsearch/logs
bootstrap.memory_lock: true  *** uncomment
# The indexing buffer is used to store newly indexed documents. When it fills up, the documents in the buffer
# are written to a segment on disk. It is divided between all shards on the node.
indices.memory.index_buffer_size: 20%
systemctl daemon-reload
systemctl enable elasticsearch.service
systemctl start elasticsearch.service
```

7. Install Kibana 5.x (for Enterprise, install Kibana 7.x)
```
wget https://artifacts.elastic.co/downloads/kibana/kibana-5.6.16.rpm
yum localinstall -y kibana-5.6.16.rpm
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
```

8. Install Python 3 (Python 3.5+) and Pip
* https://linuxize.com/post/how-to-install-python-3-on-centos-7/
* https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-centos-7
* https://www.rosehosting.com/blog/how-to-install-python-3-6-4-on-centos-7/

9. Install diskover (for Enterprise, download and extract tar.gz or zip file from ftp server instead of git clone, file contains both diskover and diskover-web)
```
cd /opt (or /usr/local)
git clone https://github.com/shirosaidev/diskover.git
cd diskover
pip3 install -r requirements.txt
cp diskover.cfg.sample diskover.cfg
vi diskover.cfg (edit for your env)
vi diskover-bot-launcher.sh (change settings at top for your env including setting python3 path)
```

10. Update sysctl.conf
```
vm.overcommit_memory = 1
net.core.somaxconn=1024
```
11. Disable Transparent Huge Files (slows down redis)
* https://www.thegeekdiary.com/centos-rhel-7-how-to-disable-transparent-huge-pages-thp/

12. Install Redis 4
* https://www.tecmint.com/install-redis-on-centos-7/

13. Install RQ info and RQ dashboard (for monitoring crawl task queues)
* https://python-rq.org/docs/monitoring/

***open firewall ports for rq-dashboard
```
firewall-cmd --add-port=9181/tcp
firewall-cmd --add-port=9181/tcp --permanent
```
14. Mount your network storage (set up client connection to storage)

NFS

* https://codingbee.net/rhcsa/nfs-how-to-set-up-an-nfs-client-on-centos-7

* https://linuxize.com/post/how-to-mount-an-nfs-share-in-linux/

* https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/nfs-clientconfig

***recommend using nfs mount options ro,noatime,nodiratime. Experiment with rdirplus and nordirplus mount options to see which performs better in your env.

SMB/CIFS

* https://www.serverlab.ca/tutorials/linux/storage-file-systems-linux/mounting-smbcifs-shares-onto-centos/

* https://wiki.centos.org/TipsAndTricks/WindowsShares

* https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/mounting_an_smb_share

See here for indexing owner/group name info:
https://github.com/shirosaidev/diskover/wiki/Indexing-owner-and-group-names

15. Run your first crawl
```
cd /opt/diskover
**start up 8 worker crawl bots
./diskover-bot-launcher.sh -w 8
**start crawling
python3 diskover.py -i diskover-<indexname> -d <storage_top_dir> -a -O
```
See more usage examples https://github.com/shirosaidev/diskover#usage-examples

## Installation How-to - diskover-web

1. Install PHP 7, Nginx (or Apache) and PHP-FPM (fastcgi)
* https://www.tecmint.com/install-php-7-in-centos-7/
* https://linuxize.com/post/install-php-7-on-centos-7/
* https://www.cyberciti.biz/faq/how-to-install-php-7-2-on-centos-7-rhel-7/
* https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-centos-7
* https://www.cyberciti.biz/faq/how-to-install-and-use-nginx-on-centos-7-rhel-7/
* https://linuxize.com/post/how-to-install-nginx-on-centos-7/
* https://linuxize.com/post/how-to-install-apache-on-centos-7/
* https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-on-centos-7

2. Install diskover-web (for Enterprise, download and extract tar.gz or zip file from ftp server instead of git clone, file contains both diskover and diskover-web).
```
cd /var/www (or wherever your nginx/apache rootdir is)
git clone https://github.com/shirosaidev/diskover-web.git
cd diskover-web
**Install composer for php
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'c31c1e292ad7be5f49291169c0ac8f683499edddcfd4e42232982d0fd193004208a58ff6f353fde0012d35fdd72bc394') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
php -r "unlink('composer-setup.php');"
cd /var/www/diskover-web/src/diskover
cp Constants.php.sample Constants.php
vi Constants.php (diskover-web config file, edit for your env)
cd /var/www/diskover-web/public (diskover-web public root folder, set apache/nginx to use this folder as public root)
ln -s dashboard.php index.php
cp extrafields.txt.sample extrafields.txt
cp smartsearches.txt.sample smartsearches.txt
cp customtags.txt.sample customtags.txt
cp costanalysis.txt.sample costanalysis.txt (Enterprise only)
chmod 660 *.txt
chown -R www-data:www-data /var/www/diskover-web (or whatever user:group nginx/apache is running as)
```
**set up diskover-web in nginx/apache

*see setting up nginx/apache above in step 1

*check nginx/apache and php is set up and using php-fpm (fastcgi)

```
vi /var/www/diskover-web/public/test.php

<?php
phpinfo();
?>

```

```
http://<host_ip>:8000/test.php
```

Example nginx server block (virtual host) config (edit for your env):

*see setting up nginx server blocks above in step 1

```
vi /etc/nginx/sites-available/diskover-web.conf
```

```
server {
        listen   8000;
        server_name  diskover-web;
        root   /var/www/diskover-web/public;
        index  index.php index.html index.htm;
        error_log  /var/log/nginx/error.log;
        access_log /var/log/nginx/access.log;
        location / {
            try_files $uri $uri/ /index.php?$query_string;
        }
        location ~ \.php(/|$) {
            try_files $uri =404;
            fastcgi_split_path_info ^(.+\.php)(/.+)$;
            #fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
            fastcgi_pass 127.0.0.1:9000;
            fastcgi_index index.php;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param PATH_INFO $fastcgi_path_info;
            fastcgi_read_timeout 900;
            fastcgi_buffers 16 16k;
            fastcgi_buffer_size 32k;
        }
}
```

```
ln -s /etc/nginx/sites-available/diskover-web.conf /etc/nginx/sites-enabled/diskover-web.conf
```

**open firewall ports for diskover-web
```
firewall-cmd --add-port=8000/tcp
firewall-cmd --add-port=8000/tcp --permanent
```

3. View index in diskover-web after crawl finishes
```
http://<host_ip>:8000/
```
