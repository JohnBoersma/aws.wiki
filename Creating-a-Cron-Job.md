cd /etc

nano chrontab

*/2 * * * * root aws s3 sync --recursive /var/www/html/ s3://[bucketname]/

service crond restart

