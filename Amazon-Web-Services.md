## EC2
### SSH to AWS
```
ssh -i "<filename>.pem" ubuntu@<Public DNS (IPv4) or public IP>
```
### Upload Files to AWS
```
scp -ri <filename>.pem ./<directory> ubuntu@<Public DNS (IPv4) or public IP>:~/Uploads
```
### Access Instance MySQL
```
sudo mysql
```
### Create A User
```
CREATE USER '<newuser>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON * . * TO '<newuser>'@'localhost';
FLUSH PRIVILEGES;
```
## Lambda
Create functions that are called by the API Gateway endpoints.
1. Click on Create Function
2. Choose Author from Scratch
3. Enter a Function Name and select a Runtime
4. Under Function Code, returned data will be produced in the exports.handler method
  - *The Handler name is comprised of <js-filename>.handler*
  - For an API modify the exports.handler method:
```
exports.handler = (event, context, callback) => {

    // CODE PERFORMED FOR THE RESPONSE GOES HERE

    const response = {
        statusCode: 200,
        body: JSON.stringify( <response-JSON> ),
    };
    callback(null, response);
    // return response;
};
```

## API Gateway/Endpoint
### Create/Build an API, preferably HTTP API
1. Select an Integration Type
   - Lambda
2. Select the name of the Lambda method
3. Give the API a name
4. Select the HTTP Method the Lambda method will use
5. Give the endpoint a path name
6. Select the Lambda method to use for the Integration Target
7. Create a Stage Name ($default, $development, $testing, etc)
### Create/Build an API with REST API
1. Click on **Create API**
2. Click on **Build** for a REST API
3. Enter an **API Name** and click on **Create API**
#### Create an API Resource
1. Click on an API Gateway
2. Click on **Create Resource** under the Actions dropdown menu
  - A resource is part of the endpoint URL *https://123$abc.execute-api.us-east-2.amazonaws.com/<stage-name>/<resource-name>*
  - Example: *https://123$abc.execute-api.us-east-2.amazonaws.com/development/tasks*
3. Enter a **Resource Name**
4. Modify **Resource Path**, if needed
  - To pass a parameter in the URL modify the resource path to include {}, for example {<resource-name>}
5. Check the box for **Enable API Gateway CORS**
#### Create an API Method for the Resource
1. Click on an API Gateway
2. Select a resource
3. Click on **Create Method** under the Actions dropdown menu
4. Select a method type a.k.a request method (GET, POST, PUT, DELETE, etc)
##### Lambda Resource
1. Select **Lambda Function** for an Integration Type
2. Enter and Select the **Lambda Function** you would like to use, and click on **Save**

## Amazon S3
Deploy Static Website to Amazon S3 from Github Repository
### Create a Bucket
1. Click on Create Bucket
2. Enter a Bucket Name 
3. Select a Region
4. Leave the other settings set to their defaults, then click on the Create Bucket button
#### Bucket Policy Examples
```
// Used with CloudFront
{
    "Version": "2008-10-17",
    "Id": "PolicyForCloudFrontPrivateContent",
    "Statement": [
        {
            "Sid": "1",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::cloudfront:user/CloudFront Origin Access Identity <origin-id>"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<bucket-name>/*"
        }
    ]
}
// Use this for custom domain names
{
    "Version": "2008-10-17",
    "Id": "PolicyForPublicContent",
    "Statement": [
        {
            "Sid": "1",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<bucket-name>/*"
        }
    ]
}
```
### Setup AWS CloudFront
1. Click on Create Distribution
2. Under the Web section click on Get Started
3. Enter information for the following:
  - Select an Origin Domain Name *(<bucket-name>.s3.amazonaws.com)*
  - Select **Yes** for Restrict Bucket Access
  - Select **Create a New Identity** for Origin Access Identity 
  - For a Comment enter some <bucket-name>-cloudfront
  - Select **Yes, Update Bucket Policy** for Grant Read Permissions on Bucket
  - Enter **index.html** for the Default Root Object
4. Click Create Distribution, and wait about 15 minutes for CloudFront to generate the distribution
*When the process is complete you will have a CloudFront Domain Name like, http://abc123xyz.cloudfrount.net that points to the bucket.*
### Setup AWS CodeBuild
1. Click Create Build Project
2. Enter information for the following:
  - Enter a Project Name *<bucket-name>-codebuild*
  - Select **GitHub** for a Source Provider
  - Select **Connect using OAuth**, if not connected already
  - Click **Connect to Github**
  - Click **Repository in my Github Account**
  - Check the box for **Rebuild Every Time a Code Change is Pushed to this Repository** under Webhook
  - Select **PUSH** for the Event Type
  - Set Branch Filter to *master*
  - Select **Manage Image** for the Environment Image
  - Select **Ubuntu** for the Operating System
  - Select **Standard** for the Runtime, or whatever is specific to the framework the website is using
  - Select **aws/codebuild/standard:1.0** for the Image or the runtime version you are using
  - Select **New Service Role** for Service Role
  - Enter a Role Name codebuild-<bucket-name>-service-role
  - Select **Use A buildspec File**
  - Uncheck CloudWatch Logs to save space
3. Click Create Build Project
### Create a Webhook File
1. Create a file named *buildspec.yml* in the root of your repository
2. Copy this code into it:
```
version: 0.1
phases:
    install:
        commands:
        - npm install
        - npm run build
        - aws s3 sync dist s3://<bucket-name> --delete
```
  - *You may need to alter this file so it gets ran when the repository has been updated.*
### Add Role Permissions
Add S3 full access permission to role *codebuild-<bucket-name>-service-role* by accessing IAM Console Panel
1. Click on **Roles**
2. Click on **codebuild-<bucket-name>-service-role**
3. Click on **Attach Policies**
4. Search for and select **AmazonS3FullAccess**, then click on **Attach Policy**
5. Go back to CodeBuild Console Panel, and **Retry Build** to start rebuilding the project