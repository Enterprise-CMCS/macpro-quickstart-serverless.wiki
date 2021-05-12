
This How-To guide details creating parameters in AWS Systems Manager Parameter Store (often abbreviated to just SSM).

### Prerequisites
- AWS Access with sufficient permissions to create SSM parameters.

### Steps
###### Using the AWS Console:
- Follow the Amazon provided instructions for [creating an SSM parameter using the console](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-create-console.html)

###### Using the AWS CLI:
- Follow the Amazon provided instructions for [creating an SSM parameter using the CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/param-create-cli.html)

### Notes
- All SSM parameters used by the quickstart are expected to be of type SecureString.  This could possibly change in the future, but all are SecureStrings as of this writing.  Be sure to check the services' README files for an authoritative list of possible SSM parameters, their types, and purpose.
