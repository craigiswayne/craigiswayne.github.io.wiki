#Get Current Magento Layout
```php
Mage::app()->getLayout();
```

######PHP File
---
```
app/code/core/Mage/Core/Model/Layout.php
```


######XML String
---
```php
Mage::app()->getLayout()->getXmlString();
```


######Specific Block
---
```php
Mage::app()->getLayout()->getBlock('top.container');
```


######Layout Children
---
```php
Mage::app()->getLayout()->getBlock('top.container')->countChildren();
```


######Get Node Template
---
```php
$node->getAttribute("template") == "banner/widget/block.phtml"
```
