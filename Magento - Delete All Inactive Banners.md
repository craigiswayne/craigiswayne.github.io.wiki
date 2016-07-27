MYSQL_USERNAME=root;
DATABASE_NAME=redsquare;

INACTIVE_BANNER_IDS=$(mysql -u $MYSQL_USERNAME -D $DATABASE_NAME -e "SELECT banner_id FROM enterprise_banner WHERE is_enabled=0");

re='^[0-9]+$';
COUNT=0;
for id in $INACTIVE_BANNER_IDS
do
  if [[ $id =~ $re ]]
  then
    COUNT=$[$COUNT+1];
    open http://local.redsquare.co.za/index.php/admin/banner/delete/id/$id/key/3f9d5dc65d76ade74191e37651cf3ddf317a60117da4f7919d69343b529637f5/;
  fi;
done;
echo "Found $COUNT banners...";
#TODO get the actual statement for this.
