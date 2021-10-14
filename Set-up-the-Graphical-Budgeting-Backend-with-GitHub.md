:warning: It is assumed that you have already created an Atlas account and a cluster. If not, go back to README.

:warning: In this Wiki, git operations are described assuming the use of GitHub Desktop. Check the Supported operating systems by GitHub Desktop.

<https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/overview/supported-operating-systems#about-supported-operating-systems>

## 1. Create a GitHub Repository
Create a GitHub account first.

<https://github.com>

Create your GitHub Repository for your Graphical Budgeting Realm App.

<https://docs.github.com/en/get-started/quickstart/create-a-repo>

:information_source: You must check “Initialize this repository with a README”. Otherwise, the branch will not be created and you will not be able to complete the GitHub Setting at the App Deployment.

<https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository>

## 2. Create a Realm App

Realm App can be created by MongoDB Cloud UI. If you get the template selection, select "select Build your own App." and click "Next".

<https://docs.mongodb.com/realm/get-started/create-realm-app/>

:information_source: You can set up the GitHub to connect to when you create a Realm App, do not set it up now. We will be setting it up in the next step.

## 3. Set up automatic deployment with GitHub

Configure automatic deployment with GitHub for your Realm app you just created. If you're good at GitHub, you can follow the link below, but if you proceed according to this Wiki, just do the following steps as this wiki assumes we are using GitHub Desktop.

:one: Install the MongoDB Realm GitHub App<br>
:two: Specify a GitHub Repository<br>
:four: Enable Automatic Deployment<br>

<https://docs.mongodb.com/realm/deploy/deploy-automatically-with-github/>

:information_source: If nothing happens when you click any of the buttons, make sure you have allowed pop-up windows in your browser settings.

:information_source: It is recommended that you set the directory name differently from the repository name for identification purposes. it might be a good idea to set your app name.

## 4. Export your Realm App Configuration

Realm App Configuration is provided by Graphical Budgeting, but realm_config.json should be replaced with the one of your environment. Export your Realm App Configuration and keep realm_config.json.

<https://docs.mongodb.com/realm/deploy/export-realm-app/>

## 5. Install GitHub Desktop on your client and Authenticate to GitHub

### 5-1. Install GitHub Desktop on your client.

<https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop>

### 5-2. Authenticating an account on GitHub.

<https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/authenticating-to-github>

## 6. Setting up GitHub Desktop

### 6-1. Clone your repository.

<https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop#cloning-a-repository>

:information_source: It might be a good idea to set the Local Path so that the last directory name is the same as the repository name.

>/…/your GitHub Repository Name

### 6-2. Set the following files types to Ignored Files.

>Repository > Repository Settings > Ignored Files

>.DS_Store<br>
>.gitattributes<br>
>.gitignore<br>

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/36267648d0b5687065b4d589b2f3a163115ad9d6/resources/ignoredfiles.png)

## 7. Download Application Configuration For Graphical Budgeting

Of course, you can run the git clone command or use GitHub Desktop, we'll simply download it from GitHub to avoid confusion.

Access to the Graphical Budgeting Repository on the GitHub, select the Code tab and click the Code button. Then you can see Download Zip and click it.

<https://github.com/graphicalbudgeting/backend-config>

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/311915bce65101fe5e704414e55ae5442a8a66b7/resources/downloadzip.png)

## 8. Extract the downloaded zip file and Override realm_config.json

### 8-1. Extract the downloaded zip file. you will see the following files and directories:

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/ad7aca8d36cd2dad9ce94e22f5703644d07f63e9/resources/gbappdir.png)

### 8-2. Replace the root directory name, "gbapp", with the directory except for the / you set in the GitHub deployment configuration at step 3.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/6647638dd47a95c4b97f6394fcec42ec2dc87b40/resources/githubdeployment.png)

### 8-3. Replace the realm_config.json with your realm_config.json.

### 8-4. Place them under the directory set as Local Path when cloning your repository.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/9ec90aa45921549aa5b5d0fb346f301ab3acf3f2/resources/localpathdir.png)

## 9. Commit changes and push them to GitHub

### 9-1. You can see the changes in the GitHUB Desktop. Write your commit message and commit your changes to main.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/0bd180d250cbd3f654ff76c6a3bfc38bea8e8931/resources/committomain.png)

### 9-2. Click Push origin to push your local changes to the remote repository.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/0bd180d250cbd3f654ff76c6a3bfc38bea8e8931/resources/pushorigin.png)

## 10. Verify that the Graphical Budgeting Backend is Properly Configured

Click Deployment in the left navigation menu of the Realm UI and select the History tab, then you can check the deployment history. And check schemas are created in Realm UI and the database is created in Cluster in Atlas UI.

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/36267648d0b5687065b4d589b2f3a163115ad9d6/resources/historygithub.png)

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/778fb9fe2a474e1ca37db45ce74790d046d9b852/resources/realmfinal.png)

![](https://github.com/graphicalbudgeting/backend-config-wiki-resources/blob/778fb9fe2a474e1ca37db45ce74790d046d9b852/resources/atlasfinal.png)

## 11. Create your user account as a system administrator

Normally, users will sign up on the Login screen, but since you have permission to log into MongoDB Cloud and you might be a system administrator for this app, you can create your account in the Realm UI.

<https://docs.mongodb.com/realm/users/create/>

:information_source: Be sure to log in to the app immediately after creating a user, so you will be registered as a system administrator.

## 12. User account settings for users other than the system administrator

In Graphical Budgeting, there are User Accounts for logging into MongoDB Cloud and App User Settings for managing access to functions and data in the app.

As described in the previous section, the system administrator creates a user account in the Realm UI of MongoDB Cloud and create the App User Settings by logging in.

Users other than the system administrator will sign up on the login screen to create their own MongoDB accounts, but the App User Settings must be created by the system administrator.

Other Settings > App User Settings

Subscription is required to set App User Settings.

Other Settings > Subscription Management

That's it, you are all set. Tell the users your App ID. Let's get started.