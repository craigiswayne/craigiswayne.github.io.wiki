# Packages / Features
see here: https://docs.google.com/spreadsheets/d/1SEu-_gLF-Q9xFnuS9cQiJEZvkV2-BTW3yxgyCZbDlxw/edit#gid=0

# Steps to working on a freelance wordpress site
1. get all requirements
1. get db dump
1. get wp-content / uploads on local machine
1. backup site onto github
1. replicate the site locally
## composer the site
```
composer init --name="craigiswayne/artistslibrary.org" --description="Website for artistslibrary.org" --author="Craig Wayne <craigiswayne@gmail.com>" --type="project" --homepage="https://www.artistslibrary.org" --stability="dev"
```
### update the composer.json
```
"repositories": [
        {
            "type": "composer",
            "url": "https://wpackagist.org"
        }
    ],
    "require": {
        "composer/installers": "~1.0"
    },
    "extra":{
        "wordpress-install-dir": "wordpress-core",
        "installer-paths":{
            "wp-content/themes/{$name}/": ["type:wordpress-theme"],
            "wp-content/mu-plugins/{$name}/": ["type:wordpress-muplugin"],
            "wp-content/plugins/{$name}/": ["type:wordpress-plugin"]
        }
    },
    "scripts":{
        "post-install-cmd": [
            "if [ -d wordpress-core ]; then rsync -rtlpP wordpress-core/* ./ --exclude='composer.json' --exclude='vendor'; fi",
            "if [ -d wordpress-core ]; then rm -rf wordpress-core; fi",
            "if [ -f wp-content/plugins/hello.php ]; then rm wp-content/plugins/hello.php; fi",
            "rm -rf wp-content/themes/twenty*"
        ]
    }
```

1. push to github
