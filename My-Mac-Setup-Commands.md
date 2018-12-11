TLDR;

```
```

---

## Steps: 

* [ ] Pair and Configure Bluetooth Keyboard and Mouse
* [ ] Open Mac Store, Update all Software
* [ ] Download Chrome (this may take a while)
* [ ] Generate ssh keys for GitHub & BitBucket: 
```
ssh-keygen -t rsa -b 4096 -C "craigiswayne@gmail.com" -f ~/.ssh/github
ssh-keygen -t rsa -b 4096 -C "craigiswayne@gmail.com" -f ~/.ssh/bitbucket
cat ~/.ssh/github.pub | pbcopy
```
* [ ] Setup Displays Arrangement
* [ ] Keep Chrome in Dock
* [ ] Sign in to Chrome
* [ ] Sign in to GitHub
* [ ] Add newly created ssh key to GitHub profile
* [ ] Clone my Repo
* [ ] Install XCode Git Utilities (This may take a while)
* [ ] Download HomeBrew https://brew.sh/: ``/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"``
* [ ] Download and Install coreutils (includes realpath): ``brew install coreutils``
* [ ] Install ZSH: ``brew install zsh``
* [ ] Install and Configure Oh-My-Zsh: ``sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"``
* [ ] Configure Terminal Theme
```
brew tap sambadevi/powerlevel9k
brew install powerlevel9k

```

* [ ] Clone wp-local-docker
* [ ] Download and Install Docker ``brew cask install docker``
* [ ] Startup Docker ``open /Applications/Docker.app``
* [ ] Download and Install Atom: ``brew cask install atom``
* [ ] Download and Install PHPStorm: ``brew cask install phpstorm``
* [ ] Download and Install Spectacle: ``brew cask install spectacle``

