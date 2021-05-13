
This Workflow details the end to end procedure for building a new environment backed by Okta.  This is commonly done for higher environments (master, val, prod, etc.) for CMS projects that fork this repository.  For this guide, we will assume we are building a new environment entitled 'val'; val is considered a higher environment upstream of the 'master' branch.

### Prerequisites
*The underlying How-to guides have prerequisites, but they will not be reiterated here*

### Steps
- [Create any/all SSM parameters](./How-to:--Create-an-SSM-parameter) needed or desired for the val environment.  A list of expected SSM parameters for each service can be found in the respective service's README.md file.
- Follow instructions to [configure a branch/environment for Okta](./How-to:--Configure-an-environment-for-Okta)
- Follow instructions to [configure an Okta application](./How-to:--Configure-an-Okta-application)


### Notes
None
