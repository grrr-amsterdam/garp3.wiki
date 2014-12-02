# Add "Confirm password" validation
Zend ships with the `Zend_Validate_Identical` validator, which checks two strings for identicality. We've added our own `Garp_Validate_Identical` which has the advantage that it knows how to check token from within subforms. Use it like so:
```
<?php
$form->addElement('password', 'pass', array('label' => 'Your password'));
$form->addElement('password', 'confirm_pass', array(
	'label' => 'Confirm password',
	'validators' => array(
		array(new Garp_Validate_Identical('pass'))
	)
));
?>
```
This will also add a data-identical-to attribute, which is used by Javascript to provide the same validation on the front-end. Unfortunately this only works when the element is created via `Garp_Form::createElement()` or `Garp_Form::addElement()` and you pass the validator directly along via the options array.
Whenever you add the validator at a later state, for instance like this:
```
<?php
$form->getElement('confirm_pass')->addValidator('Identical', false, array('token' => 'pass'));
?>
```
You must add the data-attribute yourself:

```
<?php
$form->getElement('confirm_pass')->setAttrib('data-identical-to', 'pass');
?>
```