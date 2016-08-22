### Fetching individual elements
Easy-peasy, fetch 'em by name:
```php
$foo = $form->getElement('foo'); // or:
$foo = $form->foo;
```
Note that the tag's content will be escaped when rendered. If you want to wrap it, use a decorator:
```php
$h2 = $form>createElement('html', 'h2', array(
'value' => 'feedback & suggestions',
'class' => 'foobar'
));
$h2->addDecorator('HtmlTag', array('tag' => 'div', 'class' => 'header-wrapper'));
$form->addElement($h2);
// Renders: <div class="header-wrapper"><h2 class="foobar">feedback &amp; suggestions</h2></div>
```

[Back to forms](forms)