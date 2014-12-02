
## Setting form data
To populate a form, use the populate method. In a controller, you could do something like this:
```
<?php
$form = new App_Form_MyForm();
$form->populate( $my_database_record->toArray() );
?>
```