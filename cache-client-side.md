# Disable client-side cache for a controller action
Use the following snippet in your controller method:
```
<?php
$this->_helper->cache->setNoCacheHeaders($this->getResponse());
?>
```
