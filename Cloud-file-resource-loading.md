It is possible to use one of those solutions in the project.


File upload from frontend looks like following:

![uml diagram](https://i.imgur.com/YWwWBTa.png)


# Pricing
## AWS

https://aws.amazon.com/free/

Offers following for 12 months

5GB free space

2000 monthly put (upload and bucket list) requests

20000 monthly get (download) requests


When quota is exceeded it is automatically charged from card.

There is no usage capping feature to prevent exceeding the quota and charges, but it is possible to create alerts such as sending email when 80% of bucket is full or 80% of get request limit is used.

## Selectel

Looks cheaper than other options, still waiting for a response to our free quota demand special for this project

## IBM

https://www.ibm.com/cloud/free/

No credit card is required to create account. Offers following for free account.

25GB free space

2000 monthly put (upload and bucket list) requests

20000 monthly get (download) requests


## Google

https://cloud.google.com/free/docs/gcp-free-tier

Credit card is required. Offers following for 12 months, also 300$ credit for free

5GB free space

5000 monthly put (upload and bucket list) requests

50000 monthly get (download) requests


After 12 months or 300$ credit is finished, there is a 1 month period which services are not available to use but data remaining in cloud can be saved



# Configuring Backend
## Google

Google has its own implementation for cloud upload. Following properties should be set correctly for google:

https://cloud.google.com/storage/docs/access-control/signing-urls-with-helpers#storage-signed-url-object-java

`cloud.provider=google`

`# credentials json can be downloaded by https://console.cloud.google.com/apis/credentials -> Create Credentials -> Service Account -> Grant Users Access to This Service Account -> Create Key -> JSON`

`google.credentialsPath=C:\\Users\\User_Name\\pragmatic-port-267812-27d76242250a.json`

`google.projectId=pragmatic-port-267812`

`google.bucketName=somebucket`


## AWS, Selectel, IBM

Aws,selectel and ibm use same api and properties for file upload.

If one of these is going to be used, set in application.properties

`cloud.provider=aws`


### Cloud specific properties
### AWS

https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-post-example.html

`# access key id and secret access key are visible in https://console.aws.amazon.com/iam/home#/home -> users -> user -> security credentials`

`aws.accessKeyId=AKIAI7KLKATWVCMEKGPA`

`aws.secretAccessKey=AuME0IWCfv2fcHuA6vk*********************`

`aws.region=us-east-2`

`aws.bucketName=testbucket`

`aws.bucketLink=http://${aws.bucketName}.s3.amazonaws.com`


### Selectel

https://kb.selectel.ru/54789216.html

`# access key id and secret access key are visible in https://my.selectel.ru/storage/users`

`aws.accessKeyId=111023_Someuser`

`aws.secretAccessKey=w6vbCXbHYV`


`aws.bucketName=epmbrn`

`aws.region=ru-1a`

`aws.bucketLink=https://s3.selcdn.ru/${aws.bucketName}`



### IBM

https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-post-example.html

`# access key id and secret are available in https://cloud.ibm.com/iam/serviceids -> service id -> API Keys`

`aws.accessKeyIdIbm=8f638ab50e424d5ebd999edd32876013`

`aws.secretAccessKeyIbm=193ebd53794d29e1517401**************************`

`aws.region=us-south`

`aws.bucketName=cloud-object-storage-gg-cos-standard-koy`

`aws.bucketLink=https://s3.${aws.region}.cloud-object-storage.appdomain.cloud/${aws.bucketName}`


# Manual Testing


1. Start project locally
2. Start postman and import collection https://www.getpostman.com/collections/a2d0d67b65da48479f0c
3. In postman, run request with title "get signed form" pointing the url to local backend
4. With the response parameters and a selected file, run postman request "create object"
5. Run request "list" to see the file is uploaded (public access should be allowed)


# Allowing Public Access
## AWS

To allow public access for bucket listing and downloading files,
1. Change **Block Public Access** setting in https://s3.console.aws.amazon.com/s3/buckets/bucketname/?region=us-east-2&tab=permissions
2. Add following in **Bucket Policy** (More information https://docs.aws.amazon.com/AmazonS3/latest/dev/example-bucket-policies.html#example-bucket-policies-use-case-2)

> {
>     "Version": "2012-10-17",
>     "Statement": [
>         {
>             "Sid": "PublicRead",
>             "Effect": "Allow",
>             "Principal": "*",
>             "Action": [
>                 "s3:GetObject"
>             ],
>             "Resource": [
>                 "arn:aws:s3:::bucketname/*"
>             ]
>         },
>         {
>             "Sid": "PublicRead",
>             "Effect": "Allow",
>             "Principal": "*",
>             "Action": [
>                 "s3:ListBucket"
>             ],
>             "Resource": [
>                 "arn:aws:s3:::bucketname"
>             ]
>         }
>     ]
> }

## Google Cloud

https://cloud.google.com/storage/docs/access-control/making-data-public