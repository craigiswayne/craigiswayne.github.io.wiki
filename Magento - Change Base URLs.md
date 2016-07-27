<ol>

  <li>
      Open up terminal
      <code>mysql -uroot</code>
  </li>

  <li>Paste this into your terminal. Making the necessary changes obviously.
    <code>
      SET @db       = 'boardmans';
      SET @old_url  = 'local.boardmans.co.za';
      SET @new_url  = 'dev.boardmans.co.za';
      SET @q = CONCAT('UPDATE ', @db, '.core_config_data SET value = REPLACE(value,"',@old_url,'","',@new_url,'")');
      PREPARE stmt FROM @q;
      EXECUTE stmt;

      SET @q        = CONCAT('SELECT * FROM ',@db,'.core_config_data WHERE value LIKE "%',@new_url,'%"');
      PREPARE stmt FROM @q;
      EXECUTE stmt;
      DEALLOCATE PREPARE stmt;
    </code>
  </li>

  <li>modify your /etc/hosts file accordingly
  </li>

  <li>modify the nginx.conf accordingly
  </li>

  <li>
    make sure that the included servers are adjusted accordingly
  </li>

  <li>
    this may take a while before the site loads... so you may need to clear nginx cache's... more to follow here.
  </li>
</ol>

<ol>
  <li>to change password for admin
    <code>
      UPDATE `admin_user` SET `username` = 'admin' WHERE `username` = 'Gift';
      UPDATE `admin_user` SET `password` = MD5('admin123') WHERE `username` = 'admin';
    </code>
  </li>
</ol>
