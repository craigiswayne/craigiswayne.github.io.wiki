in
web/app.php

uncomment the following:

``php
$apcLoader = new Symfony\Component\ClassLoader\ApcClassLoader(sha1(__FILE__), $loader);
$loader->unregister();
$apcLoader->register(true);
``


``bash
composer dump-autoload --optimize
``

brew install php56-opcache
brew install php56-apcu
brew services restart php56
