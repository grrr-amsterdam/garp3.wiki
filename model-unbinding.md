# Unbinding models
It's important to unbind models as well, to save performance.
Either use
```
<?php
$model->unbindModel($alias);
?>
```

or

```
<?php
$model->unbindAllModels();
?>
```