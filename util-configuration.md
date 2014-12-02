# Garp_Util_Configuration

`Garp_Util_Configuration` is created to save you a lot of these constructs:

```
<?php
// setting defaults
if (!isset($array['key'])) {
    $array['key'] = 'value';
}

// validating required keys
if (!isset($array['key'])) {
    throw Exception('key is not set');
}
?>
```
It's tedious work and boring and clutters the flow of your program.
With `Garp_Util_Configuration` these become chainable one-liners:

```
<?php
$config = new Garp_Util_Configuration($array);
$config
  ->setDefault('myKey', 'foo')
  ->setDefault('myOtherKey', 'bar')
  ->obligate('myRequiredKey')
;

var_dump($config['myOtherKey']);
?>
```

Done. 
Note that you can use an instance of this class as an array (e.g. use `count`, `isset`, or `empty`).
Converting back to a strict array is easy as well:

```
<?php
$array = $config->toArray();
?>
```