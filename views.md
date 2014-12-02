# Views

Some practical answers to common questions:

## Disable layout:

```
<?php
$this->_helper->layout->disableLayout();
?>
```

## Render custom script:

```
<?php
// Render immediately with current parameters:
$this->renderScript('post/view.phtml');

// Simply alter the view that will be rendered after the controller action finishes:
$this->_helper->viewRenderer('post/view', null, true)
?>
```

## Use particular layout:

```
<?php
$this->_helper->layout->setLayout('xml');
?>
```

## Is layout enabled?

```
<?php
$this->_helper->layout->isEnabled();
?>
```

## Use Garp layout:

```
<?php
$this->_helper->layout->setLayoutPath(GARP_APPLICATION_PATH.'/modules/g/views/layouts');
$this->_helper->layout->setLayout('dinges');
?>
```

## Do not render a view:

```
<?php
$this->_helper->viewRenderer->setNoRender(true);
?>
```

## To get to the view in a controller plugin:

```
<?php
$viewObj = Zend_Controller_Front::getInstance()->getParam('bootstrap')->getResource('view');
?>
```

## Custom view helpers

Garp defines a bunch of custom view helpers:

- [AssetUrl](view-helper-asseturl)