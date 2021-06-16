### Purpose:
The purpose of this is to create a remote login workflow that allows developers to point the client directly to a specified remote environment in AWS, this way the client is only interacting with Cognito and does not care for Okta. This workflow creates the ability to fully test authentication with cognito in a specific environment before merge.

### Approach (Overview):
The approach for this was to create an environment that allows each developer to be able to login remotely. This is a continuation of current functionality.

configureLocal.sh in ${ROOT}/services/ui-src is responsible for the following:

- Retrieving all the attributes needed for a specific branch
- Populating the environment variables to "env-config.js" (located in "services/ui-src/public")
Before all this occurs, there are a few procedures that need to be done. This document will explain the setup, in detail, below.

### Workflow:
1. Create a branch off of master. Make changes as needed. Push your branch up, this will trigger and build the AWS environment.

2. Run yarn install in all directories with package.json

services/app-api
services/stream-functions
services/ui
services/ui-auth
services/ui-src

3. Set up ctkey functionality

i. Copy the following code snippet
```ctkey () {
  mkdir -p ~/.ctkey
  if [ ! -f ~/.ctkey/ctkey.zip ]; then
    # Download the ctkey.zip arhive
    curl -o ~/.ctkey/ctkey.zip https://ctkey.s3.amazonaws.com/ctkey.zip
    # Ensure the archive will be re-extracted by removing the extracted directory
    rm -rf ~/.ctkey/ctkey
  fi
  if [ ! -d ~/.ctkey/ctkey ]; then
    # Extract the archive
    unzip ~/.ctkey/ctkey.zip -d ~/.ctkey/ctkey
  fi
  # Run the ctkey binary for OSX
  CTKEY_URL=https://cloudtamer.cms.gov
  ~/.ctkey/ctkey/ctkey-osx setenv --url=$CTKEY_URL --idms=2
}
```
4. Paste into `~/.bash_profile`(this is your users home directory)

i. Option: Using directory on mac OSX (non cli)
Open Finder and Navigate to your user directory
Enable hidden files by pressing shift + command + .
Open .bash_profile
Paste code snippet (from above)
Open ~/.zshrc
Search for source and add a new line beneath with source ~/.bash_profile
Save and close
Restart terminal, if open
ii. Option: Using macOSX and Bash (default)
In terminal, open, or create and open, ~/.bash_profile
Paste code snippet (from above)
Save and close
To persist these changes to your current terminal window run the cli command source ~/.bash_profile
iii. Option: Using ZSH
In terminal, open, or create and open, ~/.bash_profile
Paste code snippet (from above)
In terminal, open ~/.zshrc
Search for source and add a new line beneath with source ~/.bash_profile
To persist these changes to your current terminal window run source ~/.zshrc

5. Connect to cloudvpn

6. In terminal run ctkey

i. Select Username and password. Enter your EUA credentials
ii. Select your project (ex. MDCT Dev)
iii. Select AWS account (ex. [760820259496] aws-cms-oit-iusg-acct281)
iv. Select Role (ex. MDCT Developer Admin)
v. Copy the output (this should be several export statements)
vi. In terminal, in the ui-src directory, paste the contents and hit enter
vii. This will add temporary aliases for your connection information but will be lost on future uses

7. Start the dev server

i. In terminal, run `./dev local`

8. Navigate to ${ROOT}/services/ui-src

9. Run the local configuration script

i. This script will run and retrieve all the cognito environment variables required for your specific branch. Note: Ensure that your branch has been pushed to github prior to running the following steps. The deploy script will need to create the necessary Cognito User Pool before this will function.
ii. `sh configureLocal.sh <branchName>` (ex. sh configureLocal.sh feature-my-branch)
iii. Confirm success by checking `${ROOT}/services/ui-src/public/env-config.js`
a. Cognito values should no longer say placeholder, but instead have specific values

10. Signup for a cognito account in the app

i. Navigate to `http://localhost:3000/#/signup`

11. Login with your new credentials `http://localhost:3000/#/login`

### Notes
- Keep in mind that if you exit and restart the dev server after running the script all the environment variables in ${ROOT}/- services/ui-src/public/env-config.js will be reset. configureLocal.sh must be run again.

- you must have your node modules installed in each of those directories(app-api, database, ui, ui-src, ui-auth, stream-functions, uploads) or the script will silently fail

- Once the script has run, you will not need to re-run until you switch branches, restart the dev server, or restart your host machine.

- While on the same branch, you should only need to signup once but can login as many times as needed.

- Workaround (In your ui-src/public/env.config.js)

1. Line 5: COGNITO_REGION:   "us-east-1",
2. Line 6: IDENTITY POOL: cognito -> manage identify pools -> Your Branch -> sample code -> copy the red string “identity pool ID”
3. Line 7: COGNITO_USER_POOL_ID: cognito -> manage user pools -> Your Branch -> copy Pool Id (at the top of the screen)
4. Line 8: COGNITO_USER_POOL_CLIENT_ID: cognito -> manage user pools -> Your Branch -> App clients -> copy App client ID
5. Line 9: COGNITO_USER_POOL_CLIENT_DOMAIN ignore curly brackets*** : "{branch name}-login-{app client id(line 8)}.auth.us-east-1.amazoncognito.com"
