* [Update Your Mac]()

* [Install Homebrew]()

* [Install Nginx]()

* [Install PHP]()

* [Install Composer]()
  brew install composer

```bash
composer global require "laravel/installer";
echo 'export PATH="~/.composer/vendor/bin:{$PATH}"' >> ~/.bash_profile;
laravel new proj1
```

start server
``bash
cd proj1
php artisan serve
``

stopping the server
Control+C
