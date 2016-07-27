in your respective config.xml

``xml
<?xml version="1.0"?>
<global>
  <cache>
    <types>
      <{{YOUR_NAMESPACE}}_{{YOUR_MODULE_NAME}} translate="label,description" module="{{YOUR_MODULE_NAME}}">
        <label>{{YOUR_CACHE_LABEL}}</label>
        <description>{{YOUR_CACHE_DESCRIPTION}}</description>
        <tags>{{YOUR_CACHE_UNIQUE_IDENTIFIER}}</tags>
      </{{YOUR_NAMESPACE}}_{{YOUR_MODULE_NAME}}>
    </types>
  </cache>
</global>
``

Example:

``xml
<global>
<cache>
    <types>
        <em_megamenupro translate="label,description" module="megamenupro">
            <label>EM Megamenupro</label>
            <description>EM Megamenupro Cache files.</description>
            <tags>EM_MEGAMENUPRO</tags>
        </em_megamenupro>
    </types>
</cache>
</global>
``
