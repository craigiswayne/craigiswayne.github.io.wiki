atom /usr/local/etc/php/5.6/conf.d/ext-xdebug.ini

zend_extension="/usr/local/opt/php56-xdebug/xdebug.so"
xdebug.profiler_enable=1
xdebug.remote_enable=true
xdebug.remote_autostart=true
xdebug.force_display_errors=1
xdebug.remote_port=9001

zend_extension="/usr/local/opt/php56-xdebug/xdebug.so"
xdebug.profiler_enable=0
xdebug.remote_enable=0
xdebug.remote_autostart=0
xdebug.force_display_errors=1
xdebug.remote_port=9001

brew services restart php56;
