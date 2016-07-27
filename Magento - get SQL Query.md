`$query = Mage::getModel('catalog/product')->getCollection()->getSelect()->__toString();`
`$query = Mage::getModel('catalog/product')->getCollection()->getSelect(true);`
`$query = $this->getSelect()->__toString();`
`$query = $this->getSelectSql(true);`

`Mage::getResourceModel('salesrule/rule_collection')->load()->getSelectSql(true)`;
Mage::getResourceModel('enterprise_banner/catalogrule_collection')->getSelectSql(true)

Can be performed on these types$$$$$$$:
Varien_Db_Select
Collection
;
