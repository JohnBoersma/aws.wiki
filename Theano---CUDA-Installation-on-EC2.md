Go to the EC2 Dashboard

Choose Spot Requests

Request Spot Instances

Step 1: Choose and Amazon Machine Image 

Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-fce3c696  (64 bit)

Step 2: Choose an Instance Type

g2.2xlarge

Step 3: Configure Instance Details

Request Spot Instances
Maximum price > current price in at least one availability zone
Persistent request if want more than one launch if terminated
Subnet no preference to get lowest cost
IAM role s3-admin-access

Advanced Details: 

Get bootstrap file from s3 

'#!/bin/bash

sudo apt-get update -y

sudo apt-get install awscli -y

*** Places in root directory and run:

aws s3 cp s3://theanoboot/testbash.txt /home/ubuntu/ --region us-east-1

chmod 755 testbash.txt

./testbash.txt

Step 4: Add Storage

8 GIB SSD

Step 5: Tag Spot Request

Name TheanoEC2

Step 6: Configure Security Group

Create or choose SSHAccess

SSH TCP 22 Anywhere (0.0.00/0)

Step 7: Review Spot Instance Request

Launch
Select an existing key pair or create a new key pair
Create or choose GPUKey
Request Spot Instance

Once instance is running, go to terminal:

[only first time using a new .pem file]
chmod 400 GPUKey.pem

ssh ubuntu@[publicIP] -i GPUKey.pem

[only first time logging into a new server]
choose 'yes'

Now in EC2 instance: 

Find uploaded file:

ls

Terminate session: 

exit
