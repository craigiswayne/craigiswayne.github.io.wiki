http://fishpig.co.uk/magento/tutorials/direct-sql-queries/

$connection = Mage::getSingleton('core/resource')->getConnection();

$resource = Mage::getSingleton('core/resource');
$readConnection = $resource->getConnection('core_read');

$resource->getTable('salesrule/customer_group')
$this->getResource()->getTable('salesrule/customer_group')
