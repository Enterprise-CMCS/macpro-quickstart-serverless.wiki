# Overview:
There are some deploy time environment variables or secrets that need to be stored in github secrets that cannot follow the SSM parameter approach. 
Therefore, the goal of this task is to document the required variables that need to be set in github secrets when forking the repo. 

## # Environment Variables or Secrets (what they are and why they are created):
### AWS_ACCESS_KEY_ID
**Purpose: **
The Serverless Framework needs access to your cloud provider account so that it can create and manage resources on your behalf.
AWS_ACCESS_KEY_ID specifies the AWS access key used as part of the credentials for authentication.
**REQUIRED:** Yes

### AWS_SECRET_ACCESS_KEY
**Purpose: **
The Serverless Framework needs access to your cloud provider account so that it can create and manage resources on your behalf.
AWS_SECRET_ACCESS_KEY specifies the AWS secret key used as part of the credentials for authentication.
**REQUIRED:** Yes

### AWS_DEFAULT_REGION
**Purpose: **
This variable specifies the AWS Region to send requests to for commands requested.
**REQUIRED:** Yes
