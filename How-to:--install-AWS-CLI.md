The AWS Command Line Interface (CLI) is a unified tool to manage your AWS services. With just one tool to download and configure, you can control multiple AWS services from the command line and automate them through scripts.

### Notes:
- There are two versions of the AWS CLI available. Version 2 is the only officially supported version for the macpro-quickstart-serverless project, however both v1 and v2 should work. If you have the option, install AWS CLI 2.

### Prerequisites:
1. macOS:  This is the only platform this project supports

### Steps:
1. Open a browser and download [this package](https://awscli.amazonaws.com/AWSCLIV2.pkg).
1. When download has finished, double-click the downloaded file.
1. Click through the installer steps in the gui; accept all defaults.
1. Open terminal, and run `aws --version` to verify install.
   - Should print version and platform info to terminal, eg:
   ```
   aws-cli/2.2.5 Python/3.8.8 Darwin/20.4.0 exe/x86_64 prompt/off
   ```
