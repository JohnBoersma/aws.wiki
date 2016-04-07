To Amazon Linux image: 

ssh ec2-user@[ip address] -i [keyname].pem

chmod 600 [keyname].pem

Elevate privileges to root:

sudo su

yum update -y

Install Apache: 

yum install httpd -y

Check it: 

service httpd status

Turn it on: 

service httpd start

Restart Apache on reboot: 

chkconfig httpd on

Create initial page: 

cd /var/www/http
nano index.html

Note: for this to work, http access must be allowed in security group.

Show available volumes and mountpoints: 

lsblk

Check volume for data: 

file -s /dev/[volume name]

response "data" means there is no file system, just raw block storage

Format volume into file system: 

mkfs -t ext4 /dev/[volume name]
mkdir /fileserver
mount /dev/[volume name] /fileserver

Get rid of default lost+found directory: 

cd /fileserver
rm -rf lost+found/

Unmount a volume: 

umount /dev/[volume name]

Delete Bash History: 

history -c

Mount EFS volume: 

sudo mount -t nfs4 $(curl -s http:/169.254.169.254/latest/meta-data/placement/availability-zone).[dns of availability zone of efs]:/ [directory location to mount]

[for web applications, could be /var/www/html]

To download file from internet: 

wget http://...

Start Apache on reboot:

chkconfig httpd on


