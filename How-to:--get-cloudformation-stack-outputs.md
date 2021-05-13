
This project is deployed to AWS with the Serverless Framework.  Under the hood, serverless uses CloudFormation.  Service's use the concept of CloudFormation Outputs to publish and lookup information about each other.  Sometimes, a developer will want to find information about a service that's already published as part of deployment; that's where this guide hopes to help.
This guide will walk you through looking up information that's stored as a CloudFormation stack output.  In this guide, we will use the example of trying to find the ui-auth service's UserPoolId value for the 'mybranch' branch.  
The steps listed here should work for any service, any CloudFormation output, and for any branch/environment.

### Prerequisites
- AWS access with permissions to view CloudFormation stacks and outputs.

### Steps
- Login to the AWS console.
- Find and select CloudFormation from the Services menu located near the top left of the screen.
- You should be taken to a view with a list of cloudformation stacks.  If you're not, you may be at the landing page for CloudFormation; in this case, click the 'hamburger' menu icon on the left, and select Stacks.
- In the search bar, type the name of the cloudformation stack for which you want information.  In this example, we want to look at the stack built by the ui-auth service on the 'mybranch' branch; so, in this example, we search for ui-auth-mybranch.
- Click the stack name's hyperlink, in this case ui-auth-mybranch.
- Click Outputs, located in the menu bar near the top.
- Search/find the target output variable; in this example, we are looking for UserPoolId.
- Copy/note the target output variable's value; in this example, the value is us-east-1_x4gh2db2L.

### Notes
None
