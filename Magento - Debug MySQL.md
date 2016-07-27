open up this file in your project:

``lib/Varien/Db/Adapter/Pdo/Mysql.php``

and change the following:

``protected $_debug = false;``

to:

``protected $_debug = true;``

then you'll be able to see the mysql debug log at:

``var/debug/pdo_mysql.log``
