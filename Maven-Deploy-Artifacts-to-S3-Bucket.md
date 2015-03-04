### Deploying artifacts with Maven

Follow these steps to setup `mvn deploy` to automatically upload build artifacts to an Amazon S3 bucket.

We'll need the following things:
 - create an S3 bucket to store the artifacts
 - create an AWS IAM policy/user to allow maven to write to the bucket
 - setup [`maven-s3-wagon`](https://github.com/jcaddel/maven-s3-wagon) maven extension
 - configure `pom.xml`
 - add authentication data to `settings.xml`

***

First create an S3 bucket (or use an existing one) to store the artifacts.  By convention, we will use the `snapshot` and `release` paths to distinguish the artifacts (`maven-s3-wagon` will decide which to use).

Now create an AWS IAM policy that grants read/write access to the bucket.  Here's an example:

> Replace `S3_BUCKET_NAME` with the name of the artifact bucket (e.g. `artifacts.example.com`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectAcl",
        "s3:GetObjectTorrent",
        "s3:GetObjectVersion",
        "s3:GetObjectVersionAcl",
        "s3:GetObjectVersionTorrent",
        "s3:ListBucket",
        "s3:PutObject",
        "s3:PutObjectAcl",
        "s3:PutObjectVersionAcl"
      ],
      "Resource": [
        "arn:aws:s3:::S3_BUCKET_NAME/snapshot/*",
        "arn:aws:s3:::S3_BUCKET_NAME/release/*"
      ]
    }
  ]
}
```

Assign this policy to an IAM user or group.  You can create a new user or use an existing one - just get some credentials that use this policy.

Open your `pom.xml` and add the following:

> Replace `S3_BUCKET_NAME` with the name of the artifact bucket (e.g. `artifacts.example.com`)

```xml
...
<properties>
  ...
  <artifactrepo.url>S3_BUCKET_NAME</artifactrepo.url>
  ...
</properties>
...
<!-- maven-s3-wagon reads `<distributionManagement>` to determine where to upload the artifacts. -->
<distributionManagement>
  <repository>
    <id>s3.artifacts.release</id>
    <url>s3://${artifactrepo.url}/release</url>
  </repository>
  <snapshotRepository>
    <id>s3.artifacts.snapshot</id>
    <url>s3://${artifactrepo.url}/snapshot</url>
  </snapshotRepository>
</distributionManagement>
...
<build>
  <extensions>
    <extension>
      <groupId>org.kuali.maven.wagons</groupId>
      <artifactId>maven-s3-wagon</artifactId>
      <version>1.2.1</version>
    </extension>
    ...
  </extensions>
  ...
</build>
...
```

Uploading to the S3 bucket requires special permissions so you need to provide your credentials.  In order to keep sensitive credentials out of the project POMs, store these in the `~/.m2/settings.xml` file under your user directory on the local machine (if it's not there you need to create it). Here's a template:
> Replace `AWS_ACCESS_KEY_ID` and `AWS_SECRET_KEY` with the AWS IAM credentials we created earlier.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <servers>
    ...
    <server>
      <id>s3.artifacts.release</id>
      <username>AWS_ACCESS_KEY_ID</username>
      <password>AWS_SECRET_KEY</password>
      <filePermissions>AuthenticatedRead</filePermissions>
    </server>
    <server>
      <id>s3.artifacts.snapshot</id>
      <username>AWS_ACCESS_KEY_ID</username>
      <password>AWS_SECRET_KEY</password>
      <filePermissions>AuthenticatedRead</filePermissions>
    </server>
    ...
  </servers>
  ...
</settings>
```

That should do it!  Now just `mvn deploy` to upload the build artifacts to the artifact bucket.