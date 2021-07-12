To use the macpro quickstart project for your own project, follow the instructions below to setup your new environment.


### Steps:

1. Create your new repo:
   If this is a CMS project the most likely workflow will be a repo is created for you, then you will clone mirror.
   For more information on how to fork or clone mirror see link below:
`https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-on-github/duplicating-a-repository`
2. Delete all branches except master (via cli or within GitHub)

   Delete branch locally
  `git branch -d localBranchName`

   Delete branch remotely
  `git push origin --delete remoteBranchName`

3. Set the default branch to whatever branch you like. Typically this is master, main, or develop based on your preference. The quickstart uses master as the default.

`https://docs.github.com/en/github/administering-a-repository/managing-branches-in-your-repository/changing-the-default-branch`

4. Clone the wiki  

  - In order to be able to clone the quickstart wiki you will need to make a single page first. Create a blank dummy wiki page. After you create a single page you can copy the "clone this wiki" url … that's the url to push. Follow the same steps from step one on how the quickstart was forked or clone mirrored and do the same for the wiki. 

5. Enable dependabot alerts, dependency graph, and dependabot security updates:
`repository's Settings page, click the new Security & analysis tab on the left, and then click Enable next to dependency graph,dependabot alerts,  Dependabot security updates. `

6. If your repository is going to be a private repo you will need to get rid of code ql workflow. 
 
Note: Write access to the repository is required to perform these steps.
 From the console:
  - On GitHub, navigate to the main page of the repository.
  - Under your repository name, click Actions.
  - In the left sidebar, click the code ql workflow.
  - To delete the workflow run, use the  drop-down menu(...), and select Delete workflow run.
  - Review the confirmation prompt and click Yes, permanently delete this workflow run.

From the command line:
  - `rm -rf .github/workflows/codeql*`
  - `git commit & push`

7. Disable actions before pushing
  - On GitHub, navigate to the main page of the repository.
  - Under your repository name, click  Settings.
  - In the left sidebar, click Actions.
  - Under Actions permissions, select Disable Actions.

8. Remove quickstart specific references:
   Identify wiki pages that need updating that are Quickstart specific and update them accordingly. 

9. Update environment variables:
   Your repo will need a few required env variables (github secrets) 
   "AWS_DEFAULT_REGION" 

   "AWS_ACCESS_KEY_ID" (obtained from aws account)

   "AWS_SECRET_ACCESS_KEY" (obtained from aws account)

   "SLACK_WEBHOOK_URL" (optional)

   "CODE_CLIMATE_ID" (optional)

10. Getting your AWS account out of the SES sandbox:
`https://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html`

11. Verify email address:
`https://docs.aws.amazon.com/ses/latest/DeveloperGuide/verify-email-addresses-procedure.html`

12. ssm parameters: 

    Go into each service and look at the readme.md file and add each ssm parameter defined in each service
    
    For example:

    `https://github.com/CMSgov/macpro-quickstart-serverless/blob/master/services/app-api/README.md`

    For more information:

    `https://github.com/CMSgov/macpro-quickstart-serverless/wiki/How-to%3A--Create-an-SSM-parameter`
