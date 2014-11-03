These instructions should work for Debian, Ubuntu, and other Debian derivatives. For other Linux systems and Windows, there are other procedures. Before starting here, be sure to read [[Building]].

To start eXist at bootup:
* Make a new user/group for eXist to run as:
$ sudo /sbin/adduser exist exist
* Change ownership of exist to that user (note: changing ownership should be done ''before'' you start the database the first time)
```console
$ chown -R exist:exist /usr/local/opensiddur
```
* Make the exist group able to read and write all files in eXist:
```console
$ chmod -R g+rw /usr/local/opensiddur
```
* Edit the wrapper script /usr/local/opensiddur/tools/wrapper/bin/exist.sh to set your RUN_AS_USER
* Edit the wrapper configuration to set appropriate memory settings. To /usr/local/opensiddur/tools/wrapper/conf/wrapper.conf, add the following line (in the "Java additional parameters" section)
```make
wrapper.java.additional.7=-Xss16m
```
* and edit the line
```make
 # Maximum Java Heap Size (in MB)
 wrapper.java.maxmemory=128
```
to use a higher value, such as 
```make
 wrapper.java.maxmemory=1024
```
(The demo server uses 1768)

* Symbolic link the wrapper script into `/etc/init.d`
```console
 $ ln -s /usr/local/opensiddur/tools/wrapper/bin/exist.sh /etc/init.d/exist
```
* Add the wrapper script to /etc/rc?.d using /usr/sbin/update-rc.d
```console
 /usr/sbin/update-rc.d exist start 20 2 3 4 5 . stop 80 0 1 6 .
```
* If you want your user login to be able to modify eXist's configuration, add yourself to the `exist` group

#Database start-up
```console
$ /etc/init.d/exist start
```

#Database shut-down
```console
$ /etc/init.d/exist stop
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
find /usr/local/opensiddur/webapp/WEB-INF/data/export \
  -type d \
  -not -newermt `date -d "14 days ago" +%Y%m%d` \
  -name "full*" \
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
