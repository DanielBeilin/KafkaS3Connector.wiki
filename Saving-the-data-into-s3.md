The way the connector saves the data into the S3 is by dividing the data based on date into sub folders inside the bucket specified with divisions into topics and inside each topic folder a day folder (format dd/M/yyyy). 
inside the messages will be compressed according to the flush size of the task and compressed into tar.gz file. to each file there will be an index file that correlates to the indexes inside the tarball. 

In order to read the data from the bucket you can do one of three things:
1. writing a start and end date in which the connector will take the data and push it back into Kafka (Good for backups for a specific time frame)
2. writing only start date 
3. not writing a date at all which take all the date from the bucket.

The source connector will extract the tarball and push the messages into the correct topic according to the topic folder using the index file to keep the index of each message.

useful configurations:
* s3.bucket
* date.start (optional)
* date.end (optional)
* topic.list