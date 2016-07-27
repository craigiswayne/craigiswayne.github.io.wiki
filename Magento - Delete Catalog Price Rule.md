SPECIFIC catalogrule
TRANSACTION BEGIN
DELETE FROM `catalogrule_product` WHERE (rule_id = '485')
TRANSACTION COMMIT

or if you want to delete all of them
SET FOREIGN_KEY_CHECKS=0;
TRUNCATE `catalogrule`;
TRUNCATE `catalogrule_affected_product`;
TRUNCATE `catalogrule_customer_group`;
TRUNCATE `catalogrule_group_website`;
TRUNCATE `catalogrule_product`;
TRUNCATE `catalogrule_product_price`;
TRUNCATE `catalogrule_website`;
ALTER TABLE `catalogrule` AUTO_INCREMENT=1;
ALTER TABLE `catalogrule_affected_product` AUTO_INCREMENT=1;
ALTER TABLE `catalogrule_customer_group` AUTO_INCREMENT=1;
ALTER TABLE `catalogrule_group_website` AUTO_INCREMENT=1;
ALTER TABLE `catalogrule_product` AUTO_INCREMENT=1;
ALTER TABLE `catalogrule_product_price` AUTO_INCREMENT=1;
ALTER TABLE `catalogrule_website` AUTO_INCREMENT=1;
SET FOREIGN_KEY_CHECKS=1;
