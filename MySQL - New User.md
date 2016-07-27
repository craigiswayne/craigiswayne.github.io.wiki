CREATE USER IF NOT EXISTS 'cnawordpress'@'%' IDENTIFIED BY 'cnawordpress';
GRANT ALL ON *.* TO 'cnawordpress'@'%';
FLUSH PRIVILEGES;
