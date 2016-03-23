To Amazon Linux image: 

ssh ec2-user@[ip address] -i [keyname].pem

chmod 600 [keyname].pem

Elevate privileges to root:

sudo su

yum update -y