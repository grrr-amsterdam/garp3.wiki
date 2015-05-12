# Model behaviors
Behaviors provide a way to encapsulate functionality that can be shared among models. Examples include a way to automatically add the current timestamp or provide a unique slug to a record.

You can register behaviors as observers to models. They listen to [certain events](model-events) and act upon them. Note that you can spawn behaviors to register them automatically. See the [spawner config](spawn) for that.

[Draftable](model-behavior-draftable) enables users to schedule their posts to be published online at a later time.


## Behavior basics
Registering behaviors to react to model events is easy. In the init() method of the model, simply call the registerObserver() method and pass in an instance of the behavior. Behaviors take one argument; an array of configuration data that is specific to that behavior. An example:

```
<?php
$this->registerObserver(
    new Garp_Model_Behavior_Sluggable(array(
        'baseField' => 'name'
    ))
);
?>
```

## Event listening
Behaviors all inherit from Garp_Model_Helper, which itself inherits from the utility class Garp_Util_ObserverAbstract. This means an observer can simply implement certain methods that are automatically called by the model when certain events happen. The behavior may then alter the given arguments in any way they see fit. That way it's possible to change the Select object given to a fetch() call, or execute some cleanup functionality after a delete() call.

## Removing behaviors
Behaviors can be easily removed by calling **unregisterObserver()**:

```
<?php
$this->unregisterObserver('Sluggable');
// alternatively you may use an instance of the observer class:
$this->unregisterObserver($sluggable);
?>
```

_____________________________
## Core behaviors
Core behaviors are behaviors that need not be registered, they are always available and registered by the model itself because they are part of Garp core functionality. Examples include Cachable, DefaultSortable and Bindable.

Another feature exclusive to Core behaviors is that these behaviors may define when they are executed. Core behaviors have a property called $_executionPosition. It may contain one of two properties; "first" or "last" (defined as class constants Garp_Model_Helper_Core::EXECUTE_FIRST and Garp_Model_Helper_Core::EXECUTE_LAST).

Depending on this value they are either executed before or after all other behaviors (relative to the order in which they are defined, when the values of two behaviors match).

**Garp_Model_Helper_Core::EXECUTE_LAST** is the default value.

## Writing custom behaviors
It's easy to add new behaviors. Create a class that extends from Garp_Model_Behavior_Abstract, create a _setup() method and implement any of the above mentioned callback methods:

```
<?php
class App_My_Behavior extends Garp_Model_Behavior_Abstract {
    protected function $_setup($config) {
        // …
    }

    public function beforeFetch(&$args) {
        // …
    }
}
?>
```

It's as simple as that, just implement any callback method you like and act upon the various arguments you receive.

## Writing custom core behaviors
Writing custom core behaviors works exactly the same way as regular behaviors. The only two differences are that they must extend from Garp_Model_Behavior_Core and that they may define an execute position (if not, Garp_Model_Behavior_Core::EXECUTE_LAST is used).

Core behaviors must be registered within Garp_Model_Db::init() in order to be used automatically.

## Garp behaviors
- [Weighable](model-behavior-weighable)
- [Youtubeable](model-behavior-youtubeable)