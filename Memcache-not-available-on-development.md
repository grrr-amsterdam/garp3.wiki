In the common `application/configs/environment.php` there are usually two constants defined: `MEMCACHE_HOST` and `MEMCACHE_PORT` (honestly usually it's only `MEMCACHE_PORT` since `MEMCACHE_HOST` is always on the default `127.0.0.1`).

If any of these constants is defined as `NULL`, Garp won't attempt to connect to Memcache.  
For a long time Memcache has been configured "on" for development, so in older projects you should define `NULL` to prevent this error.

In `application/configs/environment.php`:

```
$memcachedPorts = array(
    'production'  => 11212,
    'staging'     => 11213,
    'development' => null
);
```

In `tests/TestHelper`:

```
define('APPLICATION_ENV', 'testing');
define('MEMCACHE_HOST', null);
define('MEMCACHE_PORT', null);
define('BASE_PATH', realpath(dirname(__FILE__) . '/..'));
```

[Back to Troubleshooting](troubleshooting)