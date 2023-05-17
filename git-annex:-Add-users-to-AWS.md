# Add users to AWS (for admin)

1. Connect to AWS S3:
   https://s3.console.aws.amazon.com/s3/home?region=ca-central-1#
2. Go to Users:
   https://console.aws.amazon.com/iam/home?region=ca-central-1#/users
3. Enter a desired username (eg jondoe)
4. Make sure the user will have programmatic access. As of May 2023, this means:
   - Check the checkbox labelled "Provide user access to the AWS Management Console".
   - In the box that appears, select the option "I want to create an IAM user".
5. Click "next".
6. **EITHER** for a new admin account, select "Add user to group", then check the checkbox for "admin".

   **OR** for a regular account, select "Attach policies directly", then check the checkboxes:
   - "manageOwnAccessKey" (for all non-admin users)
   - "READ_WRITE_S3_data-single-subject---spine-generic---neuropoly" (only if relevant)
   - "READ_WRITE_S3_data-multi-subject---spine-generic---neuropoly" (only if relevant)
7. After reviewing the details and creating the user, the confirmation page contains the log-in URL, the username, and the (temporary) password. Send these to the new user, somehow (email, slack).

# admin IAM user

To help with management.
- sign in, connect to "IAM root user"
- on the left: select user card
- click "add user"
- Access type: select Programmatic access and AWS Management Console access
- Created group: AdministratorAccess and give access

