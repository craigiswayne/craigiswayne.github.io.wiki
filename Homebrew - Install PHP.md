#Homebrew | Install PHP56 on Mac OSX
> [Reference:](https://github.com/Homebrew/homebrew-php)

###Uninstall
```bash
brew unlink php56;
brew tap homebrew/php;
brew uninstall php56;
brew uninstall php56-mcrypt;
rm -rf /usr/local/etc/php/5.6/conf.d/*;
rm -rf /usr/local/opt/php56/*;
```

```bash
  brew install homebrew/php/php56 --with-fpm;
  mkdir -p ~/Library/LaunchAgents;
  cp /usr/local/opt/php56/homebrew.mxcl.php56.plist ~/Library/LaunchAgents/;
  launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.php56.plist;
  echo 'export PATH="/usr/local/sbin:$PATH"' >> ~/.bash_profile;
  php -v;
  brew services restart php56;
```
