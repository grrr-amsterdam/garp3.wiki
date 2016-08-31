# The BlackHole casing issue

Problem: the `Zend_Cache_Backend_BlackHole` class cannot be loaded.  

Historically, this class has been in the wrong file. At this point I'm not even sure if that's Zend Framework's fault or if we changed it at some point. In any case: the classname is `BlackHole`, so the filename should be `BlackHole.php`. 

The filename used to be `Blackhole.php` however, because this is where `Zend_Cache` is looking when you configure `BlackHole` for the backend. No problem on case-insensitive systems, but stricter servers complain about the filename and search for `BlackHole.php`. Historically we patched it by symlinking `BlackHole.php` to `Blackhole.php`, keeping the latter in the repository. A laughably absurd solution, of course.

## The new solution

First of all: fix the filename. It should match the class and thus be named `BlackHole.php`. Git might not see the change on a Mac. To force git into registering the filename change you can use `git mv -f Blackhole.php BlackHole.php`.  
Then: `Zend_Cache` mangles the name. If you give it `BlackHole`, it will "normalize" to `Blackhole`. Very clever, you little shit.  
It turns out this is fixable by using `Black-Hole` or `Black_Hole`, so make sure that's what is used.

## A working example

```
$cache = Zend_Cache::factory(
  'Core',
  'Black-Hole',
  array(),
  array()
);
```

[Back to Troubleshooting](troubleshooting)