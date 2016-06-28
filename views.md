# Views

## Rendering Twig templates

Next to Zend Framework's own `phtml` templates, Garp also supports Twig rendering.

[Read more about Twig rendering in its own section](twig-rendering)

## Practical answers to common questions:

This is mostly straight up Zend Framework stuff, but it's a helpful FAQ of things you may encounter in the Garp context.

### Disable layout:

```php
$this->_helper->layout->disableLayout();
```

### Render custom script:

```php
// Render immediately with current parameters:
$this->renderScript('post/view.phtml');

// Simply alter the view that will be rendered after the controller action finishes:
$this->_helper->viewRenderer('post/view', null, true)
```

### Use particular layout:

```php
$this->_helper->layout->setLayout('xml');
```

### Is layout enabled?

```php
$this->_helper->layout->isEnabled();
```

### Use a Garp layout:

```php
$this->_helper->layout->setLayoutPath(GARP_APPLICATION_PATH.'/modules/g/views/layouts');
$this->_helper->layout->setLayout('dinges');
```

### Do not render a view:

```php
$this->_helper->viewRenderer->setNoRender(true);
```

### To get to the view in a controller plugin:

```php
$viewObj = Zend_Controller_Front::getInstance()->getParam('bootstrap')->getResource('view');
```

## Custom view helpers

Garp defines a bunch of custom view helpers:

- [AssetUrl](view-helper-asseturl)
- [Auth](view-helper-auth)
- [Config](view-helper-config)
- [Date](view-helper-date)
- [FileSize](view-helper-filesize)
- [FullName](view-helper-fullname)
- [FullTitle](view-helper-fulltitle)
- [FullUrl](view-helper-fullurl)
- [GoogleStaticMap](view-helper-googlestaticmap)
- [I18n](view-helper-i18n)
- [Image](view-helper-image)
- [NormalizeUrl](view-helper-normalizeurl)
- [Request](view-helper-request)
- [Script](view-helper-script)
- [Sitemap](view-helper-sitemap)
- [Snippet](view-helper-snippet)
- [Social](view-helper-social)
- [String](view-helper-string)
- [Video](view-helper-video)
