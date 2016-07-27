Software you will need:
- php
- editor
- git
- wp cli
-

Ensure you are familiar with the following...


Basics of Scrum
Pivotal (See below)
Jira
Logging requests for Ops

P2 process of assigning work to yourself in Jira, then pulling the story into Pivotal, tagging, sizing and starting the story
- what tags do we actually use for p2's?
-


How we use Bitbucket, Source Tree, branching, etc
Vagrant and setting up local environment

HTML5, responsiveness, why we use it or don't
http://tympanus.net/codrops/2011/11/24/top-10-reasons-to-use-html5-right-now/

Deployment Process
- Pull down latest code from repo
- Make the necessary changes
- test that WP cli is working in the project with no errors
- Commit code to the ticket specific branch
- Create a pull request
- Once the code is merged, create a build to dev (who does this?)
- get it signed off on dev from product
- push the changes to qa (does this exist? and who does this?)
- push the changes to staging (who does this?)
- get it signed off by product
- push code live

Checking error logs before and after deployment of code to live
- Will have to ssh into the servers to view logs
- enable debugging on local machine before pushing code
- amazon servers dont have any sort of logs to view, a solution will have to be found here.

Javascript Tutorial
https://javascriptforwp.com/wp-login.php
E: jared.rethman@24.com
P: A41a14aC3po!
http://zgordon.github.io/vanillapress/

Workflow
Pivotal Stuff
- When a ticket is assigned to you, you add your name to the ticket as the owner

- Ensure the story has been sized and the necessary labels have been applied
  This should already be done if the story has been pulled into the Current Log

- Once you start working on a story, click the start button.

- Once the necessary changes to your code have been checked into the repository, click on the Finish button

- Once your changes have been pushed live, click deliver

- Product Owner(s) then need to accept or reject your changes


Committing changes

- Always ensure you have the latest code BEFORE you Commit
- git pull origin master;

- Always ensure the functions you have

- Always ensure that all ignored files have been removed from the project
- Ask craig for his script

- try and get the wp-cli to work on the project
- always check the debug log for any issues


- git rm -r --cached --quiet *
- If all looks good then run the same code without the quite flag


Implementing a widget from a separate repository
cd $ROOT;
git init;
git submodule add $WIDGET_GIT_URL wp-content/plugins/$PLUGIN_NAME;
git submodule init;

Plugin Name: 24.com Article Footer Widget
Plugin URI: http://www.24.com/
Description: Add widgets to the article footer.
Author: 24.com
Version: 0.1
Author URI: http://www.24.com/

this

cd wp-content/plugins/$PLUGIN_NAME;

or
git submodule foreach git pull origin master

then cd into the project root;

git commit -am "Pulled down update to submodule_dir"

https://bitbucket.org/24dotcom/tf-content-footer.git
https://bitbucket.org/24dotcom/tf-iframe-widget.git
https://bitbucket.org/24dotcom/mh.co.za.git
