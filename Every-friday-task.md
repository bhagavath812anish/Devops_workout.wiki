1. Clear freeswitch logs

```shell
docker exec -it outboundgateway bin/bash
cd /home/data/;ls
rm -rf /home/data/freeswitch.log.2017-05*
```
2. Clear component logs on hosts

```shell
du -sh /home/vimo/contlogs
for file in /home/vimo/contlogs/*/*; do   du -sh /home/vimo/contlogs/*/${file##*/}; done
for file in /home/vimo/contlogs/*/*; do   echo "" > /home/vimo/contlogs/*/${file##*/}; done
for file in /home/vimo/contlogs/*/*; do   du -sh /home/vimo/contlogs/*/${file##*/}; done
echo "" >  /home/vimo/contlogs/logger.log
rm -rf /home/vimo/contlogs/*.log.1
du -sh /home/vimo/contlogs
```
3. Couchdb Compact & Cleanup

```shell
couchdb compact:
http://172.14.3.10:5984/_utils/
#http://172.14.1.11:5984/_utils/
http://172.14.1.16:5984/_utils/
#http://172.14.3.12:5984/_utils/index.html

````
4. Delete 30 days back autofiles
```shell
cd /home/vimo/audiofiles/
rm -rf 2017-04*
```
5. Delete 7 days back mysql backups and Mongodb

```shell

rm -rf  /home/vimo/mysqlbackup_v/s1/2017-05-1*
rm -rf  /home/vimo/mysqlbackup_v/s2/2017-05-1*
rm -rf  /home/vimo/mysqlbackup_v/s3/2017-05-1*
rm -rf  /home/vimo/mysqlbackup_v/s4/2017-05-1*
rm -rf  /home/vimo/mysqlbackup_v/backup/s1/2017-05-1*
rm -rf  /home/vimo/mysqlbackup_v/backup/s2/2017-05-1*
rm -rf  /home/vimo/mysqlbackup_v/backup/s3/2017-05-1*
rm -rf  /home/vimo/mysqlbackup_v/backup/s4/2017-05-1*
rm -rf /home/vimo/mongodb/mongodump-2017-05-1*

```

6. Check the pendiing transations.