If role does not give access to S3, and there is a user with S3 access: 

aws configure 
[add Access Key ID and Secret Access Key]

aws s3 help

aws s3 ls

For config and credential files: 

cd ~/.aws
ls

So the credentials are right there!  Not safe. That's why roles are good. 

To get instance metadata: 

curl http://<public IP>/latest/meta-data/

will show available options. Type again followed by desired option to get values.

Incomplete: 

ec2-create-snapshot

To copy a bucket:

aws s3 cp --recursive /var/www/htms s3://[bucketname]

Get list of what's in a bucket: 

aws s3 ls [bucketname]

Synchronize bucket to directory:

aws s3 sync --recursive /var/www/html s3://[bucketname]//



