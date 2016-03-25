If role does not give access to S3, and there is a user with S3 access: 

aws configure 
[add Access Key ID and Secret Access Key]

aws s3 help

aws s3 ls

For config and credential files: 

cd ~/.aws
ls

So the credentials are right there!  Not safe. That's why roles are good. 

