Below is an install guide for diskover v2 and diskover-web v2. It is written for CentOS 7.x but could also be used as a rough-guide for how to install on Ubuntu or other Linux distros. If you are looking for documentation on how to use Diskover v2, see the [v2 user guide](https://github.com/shirosaidev/diskover/wiki/Diskover-v2-Usage). To update v2 to latest version, see [v2 update guide](#updating-diskover-v2-to-latest-version). To set up Windows indexer, see [Windows guide](#running-windows-10-scanner). If you are using v1, visit the [v1 install guide](https://github.com/shirosaidev/diskover/wiki/Installation-Guide).


### Main requirements

* Python 3.5+
* Elasticsearch 7.x
* PHP 7.x + PHP-FPM
* Nginx

### Other notes

* Disabling SELinux and using software firewall are optional and not required to run diskover.
* Internet access is required during install to download packages with yum.
* Apache could be used instead of Nginx but set up is not covered in this guide.

## Installation How-to - diskover

1. Install CentOS 7.x (tested with CentOS 7.8 DVD iso using minimal install)
2. Disable SELINUX (optional, not required to run diskover, if you use selinux you will need to adjust the selinux policies to allow diskover to run)
```
vi /etc/sysconfig/selinux
change SELINUX to disabled
reboot now
```
3. Update Server
```
yum -y update
```
4. Install Java 8 JDK (OpenJDK) (req. for ES)
```
yum -y install java-1.8.0-openjdk.x86_64
```
5. Install ElasticSearch 7.x
```
yum install -y https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.9.2-x86_64.rpm
**Set JVM configuration (mem heap size)
vi /etc/elasticsearch/jvm.options
-Xms8g    ** set to 50% of Memory, up to 32g max
-Xmx8g    ** set to 50% of Memory, up to 32g max
**Set Firewall rules
firewall-cmd --add-port=9200/tcp --permanent
firewall-cmd --reload
**Update /etc/elasticsearch/elasticsearch.yml
network.host:   ** leave commented out for localhost (default) or uncomment and set to the ip you want to bind to, using "0.0.0.0" will bind to all ips
discovery.seed_hosts:   ** leave commented out for ["127.0.0.1", "[::1]"] (default) or uncomment and set to ["<host ip>"]
path.data:   ** set to fast SSD path or other fast disk
path.logs:   ** set to fast SSD path or other fast disk
bootstrap.memory_lock: true    *** uncomment
**Update elasticsearch systemd service settings
mkdir /etc/systemd/system/elasticsearch.service.d
vi /etc/systemd/system/elasticsearch.service.d/elasticsearch.conf
**Add the text
[Service]
LimitMEMLOCK=infinity
LimitNPROC=4096
LimitNOFILE=65536
**
systemctl enable elasticsearch.service
systemctl start elasticsearch.service
systemctl status elasticsearch.service
```

6. Install Kibana 7.x (optional)
```
yum install -y https://artifacts.elastic.co/downloads/kibana/kibana-7.9.2-x86_64.rpm
vi /etc/kibana/kibana.yml
**Uncomment and set the following line:
server.host: "<host ip>"
**Uncomment and set the following line if ES is not listening on localhost:
elasticsearch.hosts: ["http://<es host ip>:9200"]
**Set Firewall rules
firewall-cmd --add-port=5601/tcp --permanent
firewall-cmd --reload
systemctl enable kibana.service
systemctl start kibana.service
systemctl status kibana.service
```

7. Install Python 3 (Python 3.6.8), Pip and dev tools
```
yum -y install python3 python3-devel gcc
python3 -V
pip3 -V
```
8. Install diskover
```
** Extract diskover compressed file (from ftp server)
mkdir /tmp/diskover
tar -zxvf diskover-<version>.tar.gz -C /tmp/diskover
cd /tmp/diskover/diskover-<version>
** Copy diskover files to opt
cp -a diskover /opt/
cd /opt/diskover
** Install required python dependencies
pip3 install -r requirements.txt
** Copy default/sample configs
mkdir -p ~/.config/diskover
mkdir -p ~/.config/diskover-autotag
mkdir -p ~/.config/diskover-dupes-finder
mkdir -p ~/.config/diskover-tagcopier
cp configs/diskover/config.yaml ~/.config/diskover/
cp configs/diskover-autotag/config.yaml ~/.config/diskover-autotag/
cp configs/diskover-dupes-finder/config.yaml ~/.config/diskover-dupes-finder/
cp configs/diskover-tagcopier/config.yaml ~/.config/diskover-tagcopier/
...
** check configs/ for any other directories and copy those as well (repeat mkdir/cp steps above)
** edit diskover config file
vi ~/.config/diskover/config.yaml
** set databases > elasticsearch > host to your elasticsearch hostname/ip
```
9. Mount your network storage (set up client connection to storage)
```
*** for NFS
yum -y install nfs-utils
mkdir /mnt/nfsstor1
mount -t nfs -o ro,noatime,nodiratime server_name:/export_name /mnt/nfsstor1
*** for SMB/CIFS
yum -y install cifs-utils
mkdir /mnt/smbstor1
mount -t cifs -o username=user_name //server_name/share_name /mnt/smbstor1
```

10. Run your first crawl
```
cd /opt/diskover
**start crawling
python3 diskover.py -i diskover-<indexname> <storage_top_dir>
```

## Installation How-to - diskover-web

1. Install Nginx
```
yum -y install epel-release yum-utils
yum -y install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum -y install nginx
systemctl enable nginx
systemctl start nginx
systemctl status nginx
```

2. Install PHP 7 and PHP-FPM (fastcgi)
```
yum-config-manager --enable remi-php72
yum -y install php php-common php-fpm php-opcache php-pecl-mcrypt php-cli php-gd php-mysqlnd php-ldap php-pecl-zip php-xml php-xmlrpc php-mbstring php-json
vi /etc/php-fpm.d/www.conf
** change user = nginx and group = nginx
** uncomment and change listen.owner = nginx and listen.group = nginx
** change listen to listen = /var/run/php-fpm/php-fpm.sock
chown -R root:nginx /var/lib/php
systemctl enable php-fpm
systemctl start php-fpm
systemctl status php-fpm
```

3. Install diskover-web
```
** Extract diskover compressed file (from ftp server) ** can skip this step if you did this already when installing diskover
mkdir /tmp/diskover
tar -zxvf diskover-<version>.tar.gz -C /tmp/diskover
cd /tmp/diskover/diskover-<version>
** Copy web files to www
cp -a diskover-web /var/www/
** Edit diskover-web config
cd /var/www/diskover-web/src/diskover
cp Constants.php.sample Constants.php
vi Constants.php (diskover-web config file)
** set ES_HOST to your elasticsearch hostname/ip
cd /var/www/diskover-web/public
cp extrafields.txt.sample extrafields.txt
cp smartsearches.txt.sample smartsearches.txt
cp customtags.txt.sample customtags.txt
cp costanalysis.txt.sample costanalysis.txt
chmod 660 *.txt
chown -R nginx:nginx /var/www/diskover-web
vi /etc/nginx/conf.d/diskover-web.conf
*** add below text to diskover-web.conf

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
            fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
            #fastcgi_pass 127.0.0.1:9000;
            fastcgi_index index.php;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param PATH_INFO $fastcgi_path_info;
            fastcgi_read_timeout 900;
            fastcgi_buffers 16 16k;
            fastcgi_buffer_size 32k;
        }
}

systemctl reload nginx
**open firewall ports for diskover-web
firewall-cmd --add-port=8000/tcp --permanent
firewall-cmd --reload
```
4. View index in diskover-web after crawl finishes
```
http://<host_ip>:8000/

* default login is username: diskover and password: darkdata
* default admin login is username: admin and password: darkdata
* usernames/passwords can be set in web config file Constants.php
```


## Updating Diskover v2 to latest version

To update diskover v2, download the `update-diskover.sh` file from the diskoverspace.com ftp server's scripts directory. After downloading, edit the top of the file to include your ftp info, paths to diskover v2, and then save it and run it. This will update diskover v2 and diskover-web v2 to latest version on ftp server.

Make a backup of your existing config files:
```sh
$ cd ~/.config/diskover && cp config.yaml config.yaml.bak
$ cd <diskover-web_dir>/src/diskover && cp Constants.php Constants.php.bak
```

Run update script:
```sh
$ chmod +x update-diskover.sh
$ ./update-diskover.sh
```

Check your config files are not missing any new settings:
```sh
$ diff <diskover_dir>/configs/diskover/config.yaml ~/.config/diskover/config.yaml
$ cd <diskover-web_dir>/src/diskover && diff Constants.php.sample Constants.php 
```

## Running Windows 10 Scanner

1. Extract diskover zip file from ftp server to temp folder

2. Open a command prompt and copy diskover folder to program files
```cmd
Xcopy C:\tmp\diskover "C:\Program Files\" /E /H /C /I
```
3. Install Python

Get python 3.5+ from https://www.python.org/downloads/ or Windows Store and install

4. Install Python Modules
open a command prompt (run as administrator)
```cmd
pip3 install -r requirements-win.txt
*** If indexing to AWS Elasticsearch run
pip3 install -r requirements-aws.txt
***
mkdir %APPDATA%\diskover\
mkdir %APPDATA%\diskover-autotag\
mkdir %APPDATA%\diskover-dupes-finder\
copy "C:\Program Files\diskover\configs\diskover\config.yaml" %APPDATA%\diskover\
copy "C:\Program Files\diskover\configs\diskover-autotag\config.yaml" %APPDATA%\diskover-autotag\
copy "C:\Program Files\diskover\configs\diskover-dupes-finder\config.yaml" %APPDATA%\diskover-dupes-finder\
```

5. Setup diskover configuration file

Use Notepad to open the following configuration file

`%APPDATA%\diskover\config.yaml`

```
Setup Elastic Search Host Information

*** If using Elasticsearch in AWS

Set AWS to True (remove the # comment indicator)
aws: True

Setup AWS Elasticsearch url (remove the # comment indicator, and https://)
host: <es host endpoint>

Setup port to use AWS Port 443
port: 443

Configure Username
user: myusername

Configure Password
password: changeme
***

*** If using on-prem Elasticsearch instance

Set host information
host: <es host ip>

Set Elasticsearch port
port: 9200
***

Set replacepaths to True
replace: True
```

6. Generate an index / scan
Open a command prompt (run as administrator)
```cmd
python3 diskover.py -i diskover-<indexname> <top path>
```
