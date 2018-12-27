These instructions show how to start from scratch and build a server on Google Cloud Platform running Debian Linux (the host we use for our server). The script is not fully automated.

#Installation
What you do on your machine is marked `local$`, on the server is marked `server$`.

```console
local$ gcloud beta compute --project=[PROJECT NAME] instances create [INSTANCE NAME] --zone=[ZONE] --machine-type=n1-standard-1 --network=default --network-tier=PREMIUM --maintenance-policy=MIGRATE --service-account=[ACCOUNT]@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --tags=http-server,https-server --image=debian-9-stretch-v20180820 --image-project=debian-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=[INSTANCE NAME]
local$ gcloud compute ssh [INSTANCE NAME] --zone [ZONE]
server$ sudo useradd -c "eXist db"  exist
server$ sudo usermod -a -G staff,exist $USER
server$ logout
local$ gcloud compute ssh [INSTANCE NAME] --zone [ZONE]
server$ mkdir src
server$ cd src
server$ sudo apt install -y git maven openjdk-8-jdk ant curl libxml2 libxml2-utils texlive-xetex nginx python-lxml
server$ git clone git://github.com/opensiddur/opensiddur.git
server$ cd opensiddur
server$ git checkout master # or whatever branch you want to run
server$ export SRC=$HOME/src/opensiddur
server$ sudo ln -s $SRC/lib/jing /usr/local/bin/
server$ sudo ln -s $SRC/lib/trang /usr/local/bin/
server$ sudo ln -s $SRC/lib/saxon /usr/local/bin/
server$ sudo ln -s $SRC/lib/absolutize /usr/local/bin/
server$ sudo ln -s $SRC/lib/tei/Roma/roma2.sh /usr/local/bin/roma2
server$ cp build.properties local.build.properties
# at this point, you should edit the admin password and max.memory in local.build.properties

# to get a database backup
local$ gcloud beta compute ssh [OLD_INSTANCE]
old_server$ cd ~/src/opensiddur
old_server$ sudo service eXist-db stop
old_server$ sudo -u exist bash
old_server$ ant backup-for-upgrade
old_server$ cd /tmp
old_server$ tar zcvf exist-backup.tar.gz exist-backup/
old_server$ exit
old_server$ sudo service eXist-db start

# if you have a database backup to restore: 
local$ gcloud beta compute scp [OLD_INSTANCE]:/tmp/exist-backup.tar.gz /tmp
local$ gcloud beta compute scp /tmp/exist-backup.tar.gz [INSTANCE]:/tmp 
server$ pushd /tmp
server$ tar zxvf /tmp/exist-backup.tar.gz
server$ popd
server$ ant autodeploy-with-restore
server$ sudo chown -R exist:exist /usr/local/opensiddur
server$ sudo -u exist /usr/local/opensiddur/bin/startup.sh
# when the install is finished, press ^C to kill the server
server$ cd /usr/local/opensiddur
server$ echo -e "Y\nexist\nY\nn" | sudo tools/yajsw/bin/installDaemon.sh
server$ sudo systemctl start eXist-db
server$ cd /usr/local
server$ git clone https://github.com/opensiddur/opensiddur-client.git
server$ cd opensiddur-client
server$ git checkout release/[current]
server$ sudo ln -s  /home/$USER/src/opensiddur/nginx-dev.conf /etc/nginx/sites-enabled
server$ # put clean-exist-backups into /etc/cron.daily
server$ apt-get update
server$ sudo apt-get install -y python-certbot-nginx -t stretch-backports

# this does not work:
server$ sudo certbot --authenticator webroot --installer nginx
# Put this in /etc/cron.daily: certbot renew
server$ sudo /etc/init.d/nginx restart
```

#Database start-up
```console
$ sudo systemctl start eXist-db
```

#Database shut-down
```console
$ sudo systemctl stop eXist-db
```

# Automated daily backups
Uncomment/add the following to the `scheduler` section of conf.xml to run a backup every day at midnight:
```xml
       <job type="system" name="checkAndBackup" 
            class="org.exist.storage.ConsistencyCheckTask"
            cron-trigger="0 0 0 * * ?">
            <parameter name="output" value="export"/>
            <parameter name="backup" value="yes"/>
            <parameter name="incremental" value="no"/>
            <parameter name="incremental-check" value="no"/>
            <parameter name="max" value="2"/>
            <parameter name="zip" value="no"/>
        </job>
```

The automated daily backups will pile up in the output directory. To remove backups more than 2 weeks old, run this script through cron:
```bash
#!/bin/sh
find /usr/local/opensiddur/webapp/WEB-INF/data/export/full* \
  -maxdepth 0 \
  -type d \
  -not -newermt `date -d "14 days ago" +%Y%m%d` \
  -execdir rm -fr {} \;

find /usr/local/opensiddur/webapp/WEB-INF/data/export/report* \
  -maxdepth 0 \
  -type d \
  -not -newermt `date -d "14 days ago" +%Y%m%d` \
  -execdir rm -fr {} \;
```

#Running Cross-Origin Resource Sharing

See [[Cross Origin Resource Sharing (CORS)]]

# Upgrading 

Version 0.7.3 is the first version to provide an upgrade path from previous releases. To upgrade, shut down the database and run:

```console
$ ant backup-for-upgrade
```

which assumes that the `/tmp` directory is available. If it is not, you must first edit `local.build.properties` and add a `backup.directory` parameter to point to the directory where you want the backup to go. The default is `/tmp/exist-backup`.

Run a clean install, following the usual instructions in [[Building]], except, to install, instead of `ant autodeploy`, use:

```console
$ ant autodeploy-with-restore
```
