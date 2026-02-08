In this step, we will clone the repository into your GitHub account and deploy the frontend website to Netlify.

# 1. Click to "Deploy to Netlify"
The button below will launch a simple wizard on Netlify to help guide you in deploying your new Queue website

Use this button to deploy with default values (template) for environment variables:

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/comatrix-1/hyqueue&base=apps/web#IS_PUBLIC_BOARD=false&NEXT_PUBLIC_WAIT_TIME_MINS=3&NEXT_PUBLIC_REFRESH_INTERVAL=5000&NEXT_PUBLIC_TRELLO_BOARD_ID=replace_me&TRELLO_KEY=replace_me&TRELLO_TOKEN=replace_me&SCOPES=read,write&EXPIRATION_DURATION=1hour)

Or this below button to deploy with blanks for environment variables:

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/comatrix-1/hyqueue)

Refer to step 3 for environment variables configuration.


# 2. Select "Connect To Github"
Login and authorise Netlify for access to your GitHub account.

![Netlify Connect to Github](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/netlify-connect-to-github.png)

**Pro Tips:**

Before Netlify deploys the website, it will clone (or in engineering terms, fork) this repository into your GitHub Account.
It will then use the code found in your GitHub Account to deploy the website.
This means that you could modify the code in your GitHub account and launch the website, if there is a need to.

# 3. Add Your Configurations and Click "Save & Deploy"
### Available Configurations (VARIABLE NAME)
- _Where VARIABLE NAME is declared in brackets (), they are required_
- _Refer to [https://developer.atlassian.com/cloud/trello/guides/rest-api/authorization/](https://developer.atlassian.com/cloud/trello/guides/rest-api/authorization/) for the latest Trello authorization options._

**Repository Name**
The name of the cloned/forked Github Repository in your account.

**Application Name** (APP_NAME)
Name of the application. This helps Trello identify the application.

**Authorisation Token Duration** (EXPIRATION_DURATION)
Duration of the admin login token. This determines how you long after you login before you need to login again. Default: 1hour

**Trello Scopes** (SCOPES)
Permissions that the admin panel will have to interact with your Trello board. Default: read,write

**Admin Callback Url** (REDIRECT_URL)
URL to redirect the user to after the user authorises on Trello. e.g. https://example.com/admin/callback. This is typically the same domain as where your application is hosted at, e.g. on Netlify.

Note that you could input some placeholder instead of leaving it blank, so that it is easier to change later.

**Trello Board ID** (NEXT_PUBLIC_TRELLO_BOARD_ID)
Trello board ID from the [previous step](https://github.com/comatrix-1/hyqueue/wiki/Configuring-Trello#3-get-the-api-key-api-token-and-board-id)

**Trello API Key** (TRELLO_KEY)
Trello API Key from the [previous step](https://github.com/comatrix-1/hyqueue/wiki/Configuring-Trello#3-get-the-api-key-api-token-and-board-id)

**Trello API Token** (TRELLO_TOKEN)
Trello API Token from the [previous step](https://github.com/comatrix-1/hyqueue/wiki/Configuring-Trello#3-get-the-api-key-api-token-and-board-id)

**Refresh Interval (in milliseconds)** (NEXT_PUBLIC_REFRESH_INTERVAL)
How frequently the website refreshes to reflect the latest queue number. Defaults to 5000 i.e. 5 seconds

Note that each time the website refreshes, we invoke Netlify serverless functions. As a result, the shorter the refresh interval, the more often we will invoke these functions. If you exceed the Netlify free tier, you will be charged additional fees.

We recommend setting the Refresh Interval to a minimum of 3000. If you run a large queue and wish to stay within the free tier, we recommend increasing the Refresh Interval to 10000 or more.

**Waiting Time (in minutes)** (NEXT_PUBLIC_WAIT_TIME_MINS)
How long each person the queue is expected to take. Defaults to 3 i.e. 3 minutes

We use this to inform the participant approximately how long they will need to wait for. For example, if there are 5 persons in front of them, we will display 15 minutes.

**Public Board** (IS_PUBLIC_BOARD)
Is the Trello board you are on a public or private board. Defaults to False i.e. private board

![Netlify Configurations](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/netlify-configurations.png)

# 4. Wait For Deployment To Complete
It may take a few minutes for your new website to be deployed or launched.

Once it is up, you will see your site on the Netlify Dashboard that is similar to

![Netlify Deployed](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/netlify-deployed.png)

Visit the URL listed under your Netlify App name to see your new website. In the case above, the URL is "https://gifted-carson-0386a7.netlify.app/"

# 5. Input callback URL in environment variables
Now that you have the URL of your application, go to the environment variables settings in Netlify and input the environment variable.

![Netlify Environment Variables](https://github.com/comatrix-1/hyqueue/blob/develop/wiki/assets/netlify-environment-variables.png)

For example, if your Netlify application is deployed at "https://gifted-carson-0386a7.netlify.app/", add (or edit, if you declared it previously) an environment variable with the key "**REDIRECT_URL**" and the value "**https://gifted-carson-0386a7.netlify.app/admin/callback**". Leave the other fields as is and save. Head to the 'Deploy' tab and re-deploy for the updated environment variables to take effect.

# Summary
At this stage, you should

1. Have deployed a queue website on Netlify
1. Cloned this GitHub repository into your own account
1. Visited your new queue Website. Hurray!

You are now ready for the next step: [Additional Trello Configurations](https://github.com/comatrix-1/hyqueue/wiki/Additional-Trello-Configurations)