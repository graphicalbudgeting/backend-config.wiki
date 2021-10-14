:warning: It is assumed that you have already created an Atlas account and a cluster. If not, go back to README.

:warning: Realm CLI is available on npm. To install it on your system, ensure that you have Node.js installed.

<https://nodejs.org/en/download/>

## 1. Install the Realm CLI

Install Realm CLI on your device.

<https://docs.mongodb.com/realm/cli/#std-label-realm-cli-quickstart>

:information_source: Use Realm CLI version 2.0 or higher.

## 2. Create a Realm App

Realm App can be created by MongoDB Atlas UI or Realm CLI. Choose the one you prefer.

MongoDB Atlas UI
<https://docs.mongodb.com/realm/get-started/create-realm-app/>

Realm CLI
<https://docs.mongodb.com/realm/deploy/create-with-cli/>

## 3. Create a programmatic API Key

To log into the Realm CLI, you need to create a programmatic API key.
In MongoDB Cloud, select the Realm tab,  click Deployment in the left-hand navigation, select the Export App tab, and then click the Create Api Key button.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/0c4b2c9481aa451df86d7301359932d9b73b567c/resources/createapi.png)

## 4. Export your Realm App Configuration

Realm App Configuration is provided by Graphical Budgeting, but realm_config.json should be replaced with the one of your environment. Export your Realm App Configuration and keep realm_config.json.

<https://docs.mongodb.com/realm/deploy/export-realm-app/>

## 5. Download Realm App Configuration For Graphical Budgeting

Of course, you can run the git clone command or use GitHub Desktop, we'll simply download it from GitHub to avoid confusion.
Access to the Graphical Budgeting Repository on the GitHub, select the Code tab and click the Code button. Then you can see Download Zip and click it.

<https://github.com/graphicalbudgeting/backend-config>

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/311915bce65101fe5e704414e55ae5442a8a66b7/resources/downloadzip.png)

## 6. Extract the downloaded zip file and Override realm_config.json

Extract the downloaded zip file and place them in the directory of your choice. Then, replace the realm_config.json with your realm_config.json.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/ad7aca8d36cd2dad9ce94e22f5703644d07f63e9/resources/gbappdir.png)

## 7. Deploy Realm App for Graphical Budgeting

### 7-1. Run the following command in your terminal to authenticate with the Realm CLI.

>realm-cli login --api-key [your public API key] --private-api-key [your private API key]

<https://docs.mongodb.com/realm/cli/realm-cli-login/>
  
### 7-2. Run the following command to deploy your Realm App for Graphical Budgeting.

>realm-cli push --local [root directory of the Graphical Budgeting App Configuration] --remote [your Realm App ID or Name]

<https://docs.mongodb.com/realm/cli/realm-cli-push/>

:information_source: If you navigate into the root directory of the Graphical Budgeting App Configuration, —local option can be omitted.

Run the command and if you see the followings, you have succeeded.

>Creating draft<br>
>Pushing changes<br>
>Deploying draft<br>
>Deployment complete<br>
>Successfully pushed app up: xxxxx-xxx<br>

## 8. Verify that the Graphical Budgeting Backend is Properly Configured

Click Deployment in the left navigation menu of the Realm UI and select the History tab, then you can check the deployment history. And check schemas are created in Realm UI and the database is created in Cluster in Atlas UI.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/778fb9fe2a474e1ca37db45ce74790d046d9b852/resources/historycli.png)

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/778fb9fe2a474e1ca37db45ce74790d046d9b852/resources/realmfinal.png)

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/778fb9fe2a474e1ca37db45ce74790d046d9b852/resources/atlasfinal.png)

## 9. Create your user account as a system administrator

Normally, users will sign up on the Login screen, but since you have permission to log into MongoDB Cloud and you might be a system administrator for this app, you can create your account in the Realm UI.

<https://docs.mongodb.com/realm/users/create/>

:information_source: Be sure to log in to the app immediately after creating a user, so you will be registered as a system administrator.

## 10. User Account and App User settings for users other than the system administrator

In Graphical Budgeting, there are User Account for logging into MongoDB Cloud and App User Settings for managing access to functions and data in the app.

As described in the previous section, the system administrator creates a user account in the Realm UI of MongoDB Cloud and create the App User Settings by logging in.

Users other than the system administrator will sign up on the login screen to create their own MongoDB accounts, but the App User Settings must be created by the system administrator.

Other Settings > App User Settings

Subscription is required to set App User Settings.

Other Settings > Subscription Management

That's it, you are all set. Tell the users your App ID. Let's get started.