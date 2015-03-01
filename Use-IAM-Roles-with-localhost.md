[AWS IAM best practices](http://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html#use-roles-with-ec2) suggest using IAM roles rather than IAM users when running applications on EC2 instances.  Instead of creating an IAM user with the necessary policies and passing those credentials into the application instances, you can simply create a role with the appropriate policies, then assign the EC2 instance with the Instance Profile for that role.  In a dev environment however, you cannot assign an EC2 Instance Profile to the localhost server.  The following technique allows you to use the IAM roles with a localhost server.

1. Create an IAM user for the localhost server. (Don't worry, we only use this user as a means to assume the desired IAM role.)
2. Create an IAM role and assign the necessary policies.
3. Edit the **Trust Relationship** for the IAM role and allow the IAM user to assume the role:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::12_DIGIT_ACCOUNT_ID:user/USERNAME"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
4. Create policy Iam user, allow assume role.