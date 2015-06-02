# How to internationalise a Garp app

- In `core.ini`, change `resources.router.locale.enabled` to true.
- In `core.ini`, make sure `resources.locale.force` is set to true.
- Make sure `resources.frontController.params.locales` is an array with a couple of locales.
- Make sure `resources.locale.default` is set to something.
- Configure `resources.locale.translate.adapter` as `"Garp_I18n_Translate_Adapter_Snippet"`.
- Configure snippet model to have i18n fields (look at Melkweg for an example).
- Run `g snippet storeI18nStrings`. This takes all the strings from the file-based i18n store (e.g. garp/application/data/i18n/nl.php) and stores them as snippets. 
(note: this does not populate `snippets.ini`. Harmen is sorta working on that)
- Start adding snippets to `snippets.ini` and replace ALL hard-coded strings with `__('identifier')` (remember to escape the output!).
- Add `multilingual: true` to any existing model column that you wish to be internationalised. Remember this for new models. Spawn again.

## Querying models

When fetching from models, make sure you're fetching from the derived, localised version. Instead of using

```
$eventModel = new Model_Event();
$event = $eventModel->fetchBySlug('foobar');
```

You will need to use `Garp_I18n_ModelFactory`:

```
$modelFactory = new Garp_I18n_ModelFactory();
$eventModel = $modelFactory->getModel('Event');
$event = $eventModel->fetchBySlug('foobar');
```

### On binding models

Binding internationalized models is a little more work, because you need to let Garp know it should use a root table's relation `rule` for another model (the localized one).

This requires changing its `referenceMap` property at runtime. Use the `Garp_Model_ReferenceMapLocalizer` for this.
An example:

```
<?php
$modelFactory = new Garp_I18n_ModelFactory();
$tagModel = $modelFactory->getModel('Tag');

$localizer = new Garp_Model_ReferenceMapLocalizer($tagModel);
$localizer->populate('Model_Article');

$tagModel->bindModel('Model_Article', array(
  'modelClass' => $modelFactory->getModel('Article')
));
?>
```

## Internationalised routes
If you want to use translated routes, you need to configure a routes file per locale.
Configure this like so:

```
resources.router.routesFile.generic = APPLICATION_PATH "/configs/routes.ini"
resources.router.routesFile.nl = APPLICATION_PATH "/configs/routes_nl.ini"
resources.router.routesFile.en = APPLICATION_PATH "/configs/routes_en.ini"
```

## Linking to the same page in a different language

Coming "soon".