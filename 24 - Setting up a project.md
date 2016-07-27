Set Up a New Site
===

### You will need:
1. php
1. git
1. homebrew
1. wp cli

### Steps:
- Navigate to https://bitbucket.org/account/user/24dotcom/projects/OP
- Select the repository your site belongs to
- Copy the repository's git url
- Open up your CLI

Run the script below from your terminal and follow the prompts
- get web root from nginx (gist done)
- mkdir
- pull project
- use nginx generic server configs
- create db
- import sql into db
- use generic wp-config-sample.php file (use top gears one wp-config one)

DB_NAME='you';
DB_USER='root';
DB_PASS='Varuna2016!?';
sed -i.bak -e "s/{{DB_NAME}}/${DB_NAME}/g" ./wp-config-sample.php;
sed -i.bak -e "s/{{DB_USER}}/${DB_USER}/g" ./wp-config-sample.php;
sed -i.bak -e "s/{{DB_PASS}}/${DB_PASS}/g" ./wp-config-sample.php;
rm wp-config-sample.php.bak;
- navigate to the url
- run the install
wp search-replace 'http://www.mh.co.za' 'http://local.mh.co.za' --skip-columns=guid
wp search-replace 'https://www.mh.co.za' 'http://local.mh.co.za' --skip-columns=guid
wp search-replace 'http://mh.co.za' 'http://local.mh.co.za' --skip-columns=guid
wp search-replace 'https://mh.co.za' 'https://local.mh.co.za' --skip-columns=guid
wp search-replace 'www.mh.co.za' 'local.mh.co.za' --skip-columns=guid

#TODO
wp search-replace 'http://obox-design.com/images/ocmx-favicon.png' '' --skip-columns=guid;


echo "Add these into the wp-config.php file";
define('WP_HOME','http://local.mh.co.za');
define('WP_SITEURL','http://local.mh.co.za');


wp user update admin admin --role=administrator --user_pass=admin --display_name=Admin --first_name=Admin --user_email=craigiswayne@gmail.com --skip-plugins


- create folder
- cd into folder
- git init
- git remote add origin {{GIT_URL}}
- git pull origin master
- git submodule init
- git subdmoule update
- for each submodule do this,
  git checkout master;
  git pull origin master;
