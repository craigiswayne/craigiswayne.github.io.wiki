DB_NAME='{{DB_NAME}}';
BACKUP_DIR='{{BACKUP_DIR}}';
BACKUP_FILENAME='{{}}';
mkdir -p $BACKUP_DIR;
mysqldump --add-drop-database --add-drop-trigger --log-error=$BACKUP_DIR/sql_error.log --databases $DB_NAME > $BACKUP_DIR/$DB_NAME.bak.sql;
