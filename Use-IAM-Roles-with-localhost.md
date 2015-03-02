[AWS IAM best practices](http://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html#use-roles-with-ec2) suggest using IAM roles rather than IAM users when running applications on EC2 instances.  Instead of creating an IAM user with the necessary policies and passing those credentials into the application instances, you can simply create a role with the appropriate policies, then assign the EC2 instance with the Instance Profile for that role.  In a dev environment however, you cannot assign an EC2 Instance Profile to the localhost server.  The following technique allows you to use the IAM roles with a localhost server.

1. Create an IAM user for the localhost server. (Don't worry, we only use this user as a means to assume the desired IAM role.)
1. Create an IAM role and assign the necessary policies.
1. Edit the **Trust Relationship** for the IAM role and allow the IAM user to assume the role:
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
1. *THIS STEP MAY NOT BE NECESSARY - Create a policy for the IAM user allowing it to assume the role:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "",
      "Effect": "Allow",
      "Action": [
        "sts:AssumeRole"
      ],
      "Resource": [
        "arn:aws:iam::12_DIGIT_ACCOUNT_ID:role/IAM_ROLE_NAME"
      ]
    }
  ]
}
```

Now the IAM user will be able to assume the IAM role and its permissions.  This is done by requesting temporary AWS credentials and using them to access AWS services.  The temporary credentials have the same permissions as the IAM role.

Here is an example Java program that uses IAM user credentials (with no permissions) to assume the IAM role.  It uses the temporary credentials to read the contents of a file in an S3 bucket.  The IAM role in the example has a single policy which gives read access to the S3 bucket (the policy definition appears after the code).

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

import com.amazonaws.auth.BasicAWSCredentials;
import com.amazonaws.auth.STSAssumeRoleSessionCredentialsProvider;
import com.amazonaws.services.s3.AmazonS3Client;
import com.amazonaws.services.s3.model.S3Object;
import com.amazonaws.services.s3.model.S3ObjectInputStream;

public class STSAssumeRoleTest
{
	// IAM User credentials (long-term) for the application
	private static final String	accessKey	= "AWS_ACCESS_KEY_ID";
	private static final String	secretKey	= "AWS_SECRET_KEY";

	// the IAM role to assume temporary credentials for
	private static final String	roleARN		= "arn:aws:iam::12_DIGIT_ACCOUNT_ID:role/IAM_ROLE_NAME";

	// the bucket and object key to read (just to ensure the credentials work)
	private static final String	bucket		= "BUCKET_NAME";
	private static final String	key		= "S3_OBJECT_KEY";

	public static void main(String[] args) throws IOException
	{
		// assign a dummy session name
		String roleSessionName = "dev-session-" + System.currentTimeMillis();

		// request temporary credentials for the IAM role
		STSAssumeRoleSessionCredentialsProvider sessionCredsProvider
			= new STSAssumeRoleSessionCredentialsProvider(
				new BasicAWSCredentials(accessKey, secretKey),
				roleARN,
				roleSessionName
			);

		// connect to S3 with the temporary credentials
		AmazonS3Client s3client = new AmazonS3Client(sessionCredsProvider.getCredentials());

		// read the S3 object and print its contents
		S3Object s3obj = s3client.getObject(bucket, key);
		S3ObjectInputStream is = s3obj.getObjectContent();
		BufferedReader in = new BufferedReader(new InputStreamReader(is));
		String line = null;
		while((line = in.readLine()) != null)
			System.out.println(line);
		is.close();
	}
}
```
Policy Definition (S3 read-only)
```json
{
  "Statement": [
    {
      "Sid": "",
      "Action": [
        "s3:GetObject"
      ],
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::BUCKET_NAME/*"
      ]
    }
  ]
}
```