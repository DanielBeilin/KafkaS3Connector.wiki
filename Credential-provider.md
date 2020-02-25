Welcome to the KafkaS3Connector wiki!

This Connector connects between Kafka to and from S3 based on a deprecated spradfest connector for S3. 

The connector uses a custom way to provide credentials for the connection:

If configuration is given inside the connector using the configurations:
* s3.accessKey
* s3.secretkey

it will use them with a custom provider for the connection based on the class BasicAWSCredentials from the package com.amazonaws.auth (https://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/auth/BasicAWSCredentials.html)
otherwise it will use the default provider chain.