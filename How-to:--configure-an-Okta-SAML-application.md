
*Disclaimer:  This How-To guide does not intend to be an all inclusive and complete Okta configuration guide.  It intends to only document the specific steps needed to point/configure Okta to an environment built by the quickstart.  At a high level, there are three (or sometimes two) pieces of non-predictable information derived from an environment that must be plugged into Okta; that's what this guide documents.*

This How-To will walk through configuring an existing Okta SAML application to point back to a quickstart environment's Cognito installation.  For this guide, we will use the fictional example of the 'mybranch' environment, and step through configuring an Okta application to be connected to that environment.  

### Prerequisites
- An Okta SAML Application.
- Admin permissions for the Okta Application.
- The user pool id of the mybranch environment.  This can be found by looking at [CloudFormation stack outputs](https://github.com/CMSgov/macpro-quickstart-serverless/wiki/How-to:--get-cloudformation-stack-outputs.md) for the ui-auth-mybranch stack, and finding the UserPoolId output value.
- The Cognito user pool client domain for the mybranch environment.  This can be found by looking at [CloudFormation stack outputs](https://github.com/CMSgov/macpro-quickstart-serverless/wiki/How-to:--get-cloudformation-stack-outputs.md) for the ui-auth-mybranch stack, and finding the UserPoolClientDomain output value.
- The application endpoint url for the mybranch environment.  This can be found by looking at [CloudFormation stack outputs](https://github.com/CMSgov/macpro-quickstart-serverless/wiki/How-to:--get-cloudformation-stack-outputs.md) for the ui-mybranch stack, and finding the ApplicationEndpointUrl output value.

### Steps
-

### Notes
-
