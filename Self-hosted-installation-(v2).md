# Self hosted installation guide

## Get the code

Firstly you need to get the source code.
Go back to the root repository page and click on `Clone or download`.

Clone method require `git` installed on your server.
Download method require `zip` installed on your server. You can also unzip it on your host machine and rsync the files or drop it into a ftp.

## Configuration

Inside the `config` folder, you have a `default.json.dist`. Copy it into `config/default.json`.
Then, you need to edit the config values :
- `port`: the port you will use to listen http requests. Can also be configured as environment variable (like `PORT=5000 node index.js`
- `command`: the command name you want to use your poll inside slack
- `help_link`: a link to provide help to use the poll
- `client_id`: a value provided by slack (we will see it later)
- `client_secret`: another value provided by slack (see later)
- `token`: a value provided by slack again
- `signing_secret`: another value provided by slack again

## Create an app into slack

To use the poll in slack workspace, you need to create an app into slack.
Go to this page : https://api.slack.com/apps and click on `Create New App`.
Fill the fields : 
- App Name : what you want. This represent your app in slack app directory
- Development Slack Workspace : you need to choose a workspace to develop your app or test it before publishing

Once done, you will be redirected to your app "Basic Information"