### Avoiding circular dependencies

Avoid circular dependencies in EC2 Security Group rules.   Create ingress rules as separate resources and have them reference the security groups so that the security groups don't have to reference each other