Manually disable (turn off):
MAGENTO_ROOT=/usr/local/var/www/magento;
cd $MAGENTO_ROOT;
php shell/compiler.php disable;

Manually enable (turn on):
MAGENTO_ROOT=/usr/local/var/www/magento;
cd $MAGENTO_ROOT;
php shell/compiler.php compile;

Manually refresh:
MAGENTO_ROOT=/usr/local/var/www/magento;
cd $MAGENTO_ROOT;
php shell/compiler.php clear;
