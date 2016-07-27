http://www.pixafy.com/blog/2013/07/debugging-magento-view-in-the-browser/

Go To: app/code/core/Mage/Core/Block/Template.php
Modify getShowTemplateHints()
so that it looks like this below:

public function getShowTemplateHints()

    {

        if (isset($_GET['hints']) && $_GET['hints'] == 1) {

            self::$_showTemplateHintsBlocks = true;

            return true;    

        }

        if (is_null(self::$_showTemplateHints)) {

            self::$_showTemplateHints = Mage::getStoreConfig(self::XML_PATH_DEBUG_TEMPLATE_HINTS)

                && Mage::helper('core')->isDevAllowed();

            self::$_showTemplateHintsBlocks = Mage::getStoreConfig(self::XML_PATH_DEBUG_TEMPLATE_HINTS_BLOCKS)

                && Mage::helper('core')->isDevAllowed();

        }

        return self::$_showTemplateHints;

    }
