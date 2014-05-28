[AWS CLI Documentation](http://docs.aws.amazon.com/cli/latest/index.html)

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

### List certificates

```
aws iam list-server-certificates
```

### Delete a certificate

`CERTIFICATE_NAME` is the part after `*:server-certificate/` in the certificate's ARN.
> e.g. `arn:aws:iam::012345678901:server-certificate/`**`test.example.com-SelfSigned-2014`**

```
aws iam delete-server-certificate --server-certificate-name CERTIFICATE_NAME
```