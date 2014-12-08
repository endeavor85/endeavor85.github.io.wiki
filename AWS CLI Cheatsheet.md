[AWS CLI Documentation](http://docs.aws.amazon.com/cli/latest/index.html)

## General Usage

### Profiles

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

[list-server-certificates](http://docs.aws.amazon.com/cli/latest/reference/iam/list-server-certificates.html)

```
aws iam list-server-certificates
```

### Delete a certificate

[delete-server-certificates](http://docs.aws.amazon.com/cli/latest/reference/iam/delete-server-certificate.html)

`CERTIFICATE_NAME` is the part after `*:server-certificate/` in the certificate's ARN.
> e.g. `arn:aws:iam::012345678901:server-certificate/`**`test.example.com-SelfSigned-2014`**

```
aws iam delete-server-certificate --server-certificate-name CERTIFICATE_NAME
```

## Cloud Formation

### List stacks

[list-stacks](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/list-stacks.html)

This command will list ALL stacks, even the ones that have been deleted (for all time?).  Use the `--stack-status-filter` option to limit these results.

```
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE
```

### List stack resources

[list-stack-resources](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/list-stack-resources.html)

```
aws cloudformation list-stack-resources --stack-name STACK_NAME
```

### Validate template

[validate-template](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/validate-template.html)

This will tell you what, if anything, is wrong with your cloudformation template file. You can also use `--template-url` instead of `--template-body` when necessary.

```
aws cloudformation validate-template --template-body file://C:/path/to/the.template
```

### List stack output variables

[describe-stacks](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/describe-stacks.html)

```
aws cloudformation describe-stacks --stack-name STACK_NAME --output table --query Stacks[0].Outputs[*]
```

## Queries/Filters

* [AWS CLI Queries](http://docs.aws.amazon.com/cli/latest/userguide/controlling-output.html)
* [JMESPath](http://jmespath.readthedocs.org/en/latest/specification.html)
* [Example](https://github.com/aws/aws-cli/issues/368#issuecomment-37569541)

Example - get Value of all ec2 instance tags whose "Key" equals "Name"
```
aws ec2 describe-instances --query 'Reservations[].Instances[].Tags[*][?Key==`Name`].Value'
```

Example - get InstanceId and Value of all ec2 instance tags whose "Key" equals "Name"
```
aws ec2 describe-instances --query 'Reservations[].Instances[].{id: InstanceId, tagvalue: Tags[*][?Key==`Name`].Value}'
```

### Useful queries

#### Elastic Beanstalk

##### List an Environment's Environment Variables

(formatted)
```
aws
  --profile PROFILE
  elasticbeanstalk describe-configuration-settings
  --application-name APPLICATION_NAME
  --environment-name ENVIRONMENT_NAME
  --query "ConfigurationSettings[0].OptionSettings[?Namespace==`aws:elasticbeanstalk:application:environment`].{name: OptionName, value: Value} | sort_by(@, &name)"
  --output table
```

(copy/paste)
```
aws --profile PROFILE elasticbeanstalk describe-configuration-settings --application-name APPLICATION_NAME --environment-name ENVIRONMENT_NAME --query "ConfigurationSettings[0].OptionSettings[?Namespace==`aws:elasticbeanstalk:application:environment`].{name: OptionName, value: Value} | sort_by(@, &name)" --output table
```

> To hide `null` values add the following to the query option: ` | [?not_null(value)]` (using a pipe expression)

> Results are sorted by name using the query expression ` | sort_by(@, &name)`

#### S3

##### Show bucket size

This command will show the sum of a bucket's content size and the number of objects in the bucket.

(formatted)
```
aws
  --profile PROFILE
  s3api list-objects
  --bucket BUCKET_NAME
  --output json
  --query "[sum(Contents[].Size), length(Contents[])]"
```

(copy/paste)
```
aws --profile PROFILE s3api list-objects --bucket BUCKET_NAME --output json --query "[sum(Contents[].Size), length(Contents[])]"
```