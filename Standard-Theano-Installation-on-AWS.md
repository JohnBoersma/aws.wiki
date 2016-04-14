EC2 Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-fce3c696 64-bit

g2.2xlarge

Maximum price

IAM role s3-Admin-Access

Security Group with SSH access

Key Pair GPUKey.pem

ssh ubuntu@52.91.197.171 -i GPUKey.pem

sudo apt-get update -y

sudo apt-get -y dist-upgrade

sudo apt-get install -y gcc

sudo apt-get install -y python-numpy

sudo apt-get install -y python-scipy

sudo apt-get install -y python-dev

sudo apt-get install -y python-pip

sudo apt-get install -y python-nose

sudo apt-get install -y g++

sudo apt-get install -y libopenblas-dev

sudo apt-get install -y git

sudo pip install Theano

