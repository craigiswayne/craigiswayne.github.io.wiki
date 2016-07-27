get_nginx_conf(){
  NGINX_CONF=$((nginx -V) 2>&1);

  if [[ $1 == "" ]]
  then
    echo "";
    exit;
  fi

  for conf in $NGINX_CONF
  do
    if [[ $conf == *"="* && $conf == *"$1"* ]]
    then
      CONF_VALUE=$(echo $conf| cut -d'=' -f2);
      echo $CONF_VALUE;
    fi;
  done;
}
NGINX_CONF_FOLDER=$(dirname $(get_nginx_conf conf-path));
