_**## AWS Pricing Estimate ##**_

We use the following services provided by AWS for the implementation of various functionalities in our app and website.

**EC2 instance.**

**S3 storage.**

**Dynamo database.**

**1. EC2 instance:**

This is a server that receives the requests and responds to them from the app and the hospital management website.

**Use Cases:**

1. Survey service: This service helps hospitals to push surveys to parent users.

2. Registration service: hospital registration and login.

3. Permission service: This service lets hospitals give permission to the researchers to access the videos of that particular hospital.

16GB Ram and 4vCPU (t4g.xlarge instance) : 64.54 USD per month.


**2. S3 Storage:**

This is a secured storage service by AWS. 

**Use Cases:**

Each hospital has its own s3 bucket which has videos of its patients.

I have assumed initially we have 100 parent users and each parent user uploads 500MB video every week, 4 times in a month. The total Data required would be 200 GB per month (This increases every month as the users keep uploading their videos).

Considering a 500GB S3 storage instance: 14.27 USD per month


**3. DynamoDB**

AWS provides DynamoDB which is a NoSQL database as a service.

**Use Cases:**

We store the user, hospital, researcher’s login credentials and data in this NoSql DB provided by AWS.

Below is the price of a 5GB database which would be more than enough at any point of time in the future.
Upfront + Monthly cost : 180 USD per year + 27 USD per month 

The total estimated cost of AWS services: 180USD upfront + 109.9 USD monthly 

Also attached is the AWS Estimate report CSV from AWS Website, for detailed information about the instances we will be using and prices. Link 


**AWS Estimate for Testing**

**1. EC2 instance:**

This is a server that receives the requests and responds to them from the app and the hospital management website.
Use Cases:
1. Survey service: This service helps hospitals to push surveys to parent users.
2. Registration service: hospital registration and login.
3. Permission service: This service lets hospitals give permission to the researchers to access the videos of that particular hospital.

Linux, 4GB Ram, 2 Cores CPU: 18 USD per month.


**2. S3 Storage:**

This is a secured storage service by AWS. 

**Use Cases:**

Each hospital has its own s3 bucket which has videos of its patients.

I have assumed initially we have 100 parent users and each parent user uploads 500MB video every week, 4 times in a month. The total Data required would be 200 GB per month (This increases every month as the users keep uploading their videos).

Considering a 30GB S3 storage instance: less than 1 USD per month.


**3. DynamoDB**

AWS provides DynamoDB which is a NoSQL database as a service.

**Use Cases:**

We store the user, hospital, researcher’s login credentials and data in this NoSql DB provided by AWS.

Below is the price of a 5GB database which would be more than enough at any point in time in the future.

Upfront + Monthly cost : 180 USD per year + 11.41 USD per month.


**Total Cost for testing: 180 USD Upfront +  30.41 per month.**






​​


