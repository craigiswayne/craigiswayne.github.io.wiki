

Example:

``xml
<?xml version="1.0.0" ?>
<global>
<events>
    <adminhtml_cache_refresh_type>
        <observers>
            <megamenupro>
             <class>EM_Megamenupro_Model_Observer</class>
                <type>singleton</type>
                <method>cleanCacheType</method>
            </megamenupro>
        </observers>
    </adminhtml_cache_refresh_type>
</events>
</global>
``
