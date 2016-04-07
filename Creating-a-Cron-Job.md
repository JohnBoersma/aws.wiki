cd /etc

nano crontab

*/2 * * * * root aws s3 sync --recursive /var/www/html/ s3://[bucketname]/

service crond restart

service crond status

service crond stop

To start cron on reboot: 

chkconfig crond on



