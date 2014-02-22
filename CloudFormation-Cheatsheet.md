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