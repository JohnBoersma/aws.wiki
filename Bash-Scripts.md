\#!/bin/bash

yum install httpd -y

yum update -y

aws s3 cp s3://<bucketname>/<filename> /var/www/html/

[or, omit /<filename> to copy entire bucket]

service httpd start

chkconfig httpd on
