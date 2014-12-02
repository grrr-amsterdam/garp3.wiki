# Static cache controller actions
Add the following to your controller:
```
<?php
public function init() {
    $this->_helper->cache(array('index', 'termsandconditions', 'about'));
}
?>
```

Where the various names in the array are controller actions. This will save requests to those actions as HTML files in */public/cached/*.

In order to clear these cached files, you must tag certain paths with model names. Changes to these models will then automatically clear the cache.
Add these tags to **/application/configs/cache.ini**, like this:
```
; Cinema
staticcaching.tags.Model_Cinema[] = "index.html"
staticcaching.tags.Model_Cinema[] = "events.html"
```
(*index.html* is the cached version of a call to */*, while *events.html* refers to */events*)

```
; Event
staticcaching.tags.Model_Event[] = "events*"
staticcaching.tags.Model_Event[] = "zoek*"

; Genre
staticcaching.tags.Model_Genre[] = "events.html"
staticcaching.tags.Model_Genre[] = "films.html"
```

Note that the paths can contain wildcards. Under the hood these paths are fed directly to bash's *rm* – to give you an idea how to format these paths. You should choose paths created from actions that read from the given model. 
