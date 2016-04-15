Bitfusion Boost Ubuntu 14 Cuda 7

g2.2xlarge

Maximum price

IAM role s3-Admin-Access

Security Group with SSH 

GPUKey.pem

ssh ubuntu@[ip] -i GPUKey.pem

sudo apt-get install python-numpy -y

sudo apt-get install python-scipy python-dev python-pip python-nose g++ libopenblas-dev git -y

sudo pip install Theano

Test the nvidia driver functionality:

/usr/local/cuda-7.0/samples/bin/x86_64/linux/release/deviceQuery

nvidia-smi

Comments and support requests go here:

amisupport@bitfusion.io

I probably now need to install the CUDA Toolkit

