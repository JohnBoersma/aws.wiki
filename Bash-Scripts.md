\#!/bin/bash

yum install httpd -y

yum update -y

aws s3 cp s3://[bucketname]/[filename] /var/www/html/

aws s3 cp s3://[bucketname] /var/www/html --recursive

service httpd start

chkconfig httpd on

echo '[text]' > /var/www/html/index.html

Complete bootstrapscript from RDS setup: 

#!/bin/bash

yum install httpd php php-mysql -y

yum update -y

chkconfig httpd on

service httpd start

echo "<?php phpinfo();?>" > /var/www/html/index.php

cd /var/www/html

wget https://s3-eu-west-1.amazonaws.com/acloudguru/connect.php

And here's the referenced php file: 

<?php

$username = "acloudguru";

$password = "acloudguru";

$hostname = ""; 

$dbname = "acloudguru";

//connection to the database

$dbhandle = mysql_connect($hostname, $username, $password) 

  or die("Unable to connect to MySQL");

echo "Connected to MySQL using username - $username, password - $password, host - $hostname<br>";

$selected = mysql_select_db($dbname,$dbhandle) 

  or die("Could not select database");

echo "Connected to Database - $dbname";

?>

Necessary /html permissions: 

chown -R apache.apache html
chmod -R 755 html


