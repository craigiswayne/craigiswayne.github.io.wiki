Adding a Submodule
====

ROOT="./"
SUBMODULE_GIT_URL="";
SUBMODULE_FOLDER="";

cd $ROOT;
git init;
git submodule init;
git submodule add $SUBMODULE_GIT_URL $SUBMODULE_FOLDER;
https://bitbucket.org/24dotcom/tf-iframe-widget.git
see here:
https://git-scm.com/book/en/v2/Git-Tools-Submodules


Removing a Submodule
===

SUBMODULE_FOLDER="wp-content/plugins/tf-iframe-widget"

git submodule deinit $SUBMODULE_FOLDER;
git rm $SUBMODULE_FOLDER;
git rm -r --cached $SUBMODULE_FOLDER;

http://stackoverflow.com/questions/1260748/how-do-i-remove-a-submodule
