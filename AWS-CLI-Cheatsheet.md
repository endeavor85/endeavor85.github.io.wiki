## General Usage

Configure multiple AWS accounts (or IAM users) using the `~/.aws/config` file:

```
[default]
aws_access_key_id=###
aws_secret_access_key=###
region=us-east-1

[profile personal]
aws_access_key_id=###
aws_secret_access_key=###
region=us-east-1

[profile business]
aws_access_key_id=###
aws_secret_access_key=###
region=us-east-1
```

Now when using the AWS CLI, specify the profile using the `--profile` option:

```
aws --profile=business ...
```

## Manage SSL Certificates
