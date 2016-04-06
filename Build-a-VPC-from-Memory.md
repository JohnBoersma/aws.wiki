Go into VPC

Your VPCs

Create VPC

Name tag

CIDR block 10.0.0.0/16

Default Tenancy

Yes, Create

Route Tables (automatically created)

Subnets

Create Subnet

Select VPC

Pick an AZ

CIDR block 10.0.1.0/24

Name tag made up of CIDR-AZ, like 10.0.1.0-us-east-1b

Yes, Create

Create more: 10.0.2.0 in 1c, etc.

For each, go to Route Table and check "local" routes to entire VPC

Internet Gateway

Create Internet Gateway

Name "metricmodel-IGW"

Yes, Create

Attach to VPC

Yes, Attach

Create Route Table to connect Internet Gateway to subnets 

Name MyInternetRouteTable

Choose new VPC

Yes, Create

Click on Routes

Edit

Add Another Route

Select Target, pick the new Internet Gateway

Destination 0.0.0.0/0

Save

Look at Subnet Associations

Associate with Subnet to give that subnet internet accessibility

Edit

Check subnet desired to have internet access 

Save

Deploy an EC2 instance in the internet facing subnet, and a non-internet facing subnet

Go to EC2

Launch Instance

Amazon AMI

t2 micro

Network: select VPC

Select web-facing subnet

Auto-assign public IP: Enable

Tag MyWebServer1

Create a new security group

Allow SSH and HTTP access to everywhere

Launch

Create a new key pair

Download

Cut and paste key into clipboard

launch instances

View Instances

Launch another one

t2 micro

Select network (VPC), subnet that is not internet enabled

Tag MyDBServer

Put in same security group as first subnet server

Review and Launch

Launch

Use same key pair as other subnet / server

Launch Instance

nano MyNewKeyPair.pem paste in key pair

Get public IP address for web-accessible subnet

ssh ec2-user@<ip address> -i MyNewKeyPair.pem

yes

chmod 600 MyNewKeyPair.pem

ssh

sudo su

yum update -y

Get private IP address of DB server

Create private key using nano, cut and paste

chmod it

ssh into private IP instance

sudo su

yum update -y fails

Security Groups

Create Security Group

Security Group Name, Description MyNATSG

Assign to VPC

Create

Type HTTP, Source Custom IP of DB Subnet

Same for HTTPS

Save

Same on Outbound

Back to EC2

Launch Instance

Community AMIs

search on nat

Select amzn-ami-vpc-nat-hvm...gp2

t2 micro

next

Network choose VPC

Choose public subnet

Disable auto-assign public IP

Tag MyNATVM

Review and Launch

Put in MYNATSG security group

Review and Launch

Ignore port 22 warning

Launch

Use MyNewKeyPair.pem

Launch Instance

View Instances

Elastic IPs

Allocate New Address

Yes, Allocate

Close

Associate Address

Instance MyNATVM

Associate

EC2

Select NAT

Actions Networking Change Source / Dest. Check

Yes, Disable

VPC

Route Tables

Select Main (not public) Route Table

Routes

Edit

Add Another Route

Target MyNATVM

Destination 0.0.0.0/0

Save

For DB Server

yum update -y

Now it works 

yum install mysql -y




