MYSQL_USERNAME=root;
PROJECT_NAME=boardmans;
DATABASE_NAME=$PROJECT_NAME;
SECRET_KEY=0c01432d2c68260b55e5c8b8a25a8261d2e9132d372c624d56a73d54654df02d;
PROTOCOL=http
SUBDOMAIN=local;
TLD=co.za;
HOSTNAME=$SUBDOMAIN.$PROJECT_NAME.$TLD;
INACTIVE_SALESRULE_IDS=$(mysql -u $MYSQL_USERNAME -D $DATABASE_NAME -e "SELECT rule_id FROM salesrule WHERE is_active=0 OR to_date < date(NOW())");

re='^[0-9]+$';
COUNT=0;
for id in $INACTIVE_SALESRULE_IDS
do
  if [[ $id =~ $re ]]
  then
      COUNT=$[$COUNT+1]
      open $PROTOCOL://$HOSTNAME/index.php/admin/promo_quote/delete/id/$id/key/$SECRET_KEY/;
  fi
done;
echo "Found $COUNT items";
