sed -i.bak -e 's/\({{\)\(mysql_username\)\(}}\)/root/g' ~/Downloads/local.xml

sed -i.bak -e 's/www.topgear.co.za/local.topgear.co.za/g' topgear.sql
grep -c "www.topgear.co.za" topgear.sql

Count occurences of string in a file
grep -c "NEEDLE" FILE
