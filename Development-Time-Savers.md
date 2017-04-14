I often find myself doing mundane tasks as a developer... tasks that can actually be automated or just simpler....

even if it's saving just 10 seconds... they all add up...

Below I list a few things i've added to my life in order to save some time whilst developing...

## Git ##
### Pushing changes to the current branch by default ###
Add the followng to your ``~/.gitconfig``
```
config push.default=current
```

which will allow you to just type

```
git push;
```

instead of
```
git push origin master;
# or whatever branch you're on
```

---

### Getting the latest code from a specific branch ###
Add the following to your ``~/.bash_profile``

```
function get_latest_code {

  if [ -z $1 ]
  then
    branch=$(git symbolic-ref --short -q HEAD);
  else
    branch=$1;
  fi;

  # SAFELY FALLBACK
  if [ -z $branch ]
  then
      branch=master;
  fi;

  git fetch --all;
  git checkout $branch;
  git pull origin $branch;
  git submodule update --init --recursive;
}
```
#### Usage: ###

```
#In your git root, run the following
get_latest_code
# will pull from the current branch

get_latest_code master
# will pull from the master branch
```
