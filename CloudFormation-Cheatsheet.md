### Documentation

* [AWS::CloudFormation::Init](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-init.html)
* [cfn-hup](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-hup.html)

### Validate Template
To validate a cloudformation template, run the following command:
```
aws cloudformation validate-template --template-body file://C:\path\to\the.template
```

### Ordering Resources
To specify the order that resources are created, use the "[DependsOn](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-dependson.html)" attribute.  For example, the following will wait to initiate the creation of the Route53 DNS record until after the EC2 instance is created:

```json
{
	...,
	"Ec2AgentHost" : {
		"Type" : "AWS::EC2::Instance",
		...
	},
	"Route53AliasRecord" : {
		"Type" : "AWS::Route53::RecordSet",
		"DependsOn" : "Ec2Instance",
		"Properties" : {
			...
		}
	},
	...
}
```

### Updating application versions

To run a new version of an application without rebuilding the entire stack, use `cfn-hup`.  It will poll (at a specified interval) for changes to a given resource.  Using `Resources.Ec2CFTest.Metadata.AWS::CloudFormation::Init` as the resource path to have `cfn-hup` watch `AWS::EC2::Instance` metadata.  Create a dummy key under metadata and have its value be a reference to some parameter.  If the parameter changes, `cfn-hup` will trigger the registered update hook.  You just need to run a `configSet` with the tasks necessary to download the new version of the application, stop the old version, then execute the new version.

[Example template (gist)](https://gist.github.com/endeavor85/e85309b69df8f9da28d4)