# Add users to AWS (for admin)

Connect to AWS S3:
https://s3.console.aws.amazon.com/s3/home?region=ca-central-1#

Go to Users:
https://console.aws.amazon.com/iam/home?region=ca-central-1#/users
Enter a desired username (eg jondoe)
Check: Programmatic access
Click "add", and then "Add to group: admin"
Skip the "tag" page,
Click "create user". A page appears, the the KEY and Secret Key. 

# admin IAM user

To help with management.
- sign in, connect to "IAM root user"
- on the left: select user card
- click "add user"
- Access type: select Programmatic access and AWS Management Console access
- Created group: AdministratorAccess and give access

