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



