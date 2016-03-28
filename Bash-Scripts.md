\#!/bin/bash

yum install httpd -y

yum update -y

aws s3 cp s3://[bucketname]/[filename] /var/www/html/

aws s3 cp s3://[bucketname] /var/www/html --recursive

service httpd start

chkconfig httpd on

echo '[text]' > /var/www/html/index.html