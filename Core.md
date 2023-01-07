# Config

- Core Config is a global configuration.
- The configuration is set in a static array.
- Data is design as Key-Value pair

```php
use SkiddPH\Core\Config;
```

### Config.set(key, value)

Set configuration value

```php
Config::set('key', 1); // array('key' => 1)
```

Using sub keys

> You can use many sub keys as you want. (e.g. 'key.sub1.sub2.sub3.sub...')

```php
Config::set('key.sub', 1); // array('key' => ['sub' => 1])
Config::set('key.sub2', 1); // array('key' => ['sub' => 1, 'sub2' => 1])

// Overriding values
Config::set('key' => []); // array('key' => [])
```

Overriding configuration static array

```php
Config::set('', ['key' => 1]); // array('key' => 1)
// or
Config::set(null, ['key' => 1]); // array('key' => 1)

// Warning: Do not do this
Config::set(null, "new value"); // "new value"
```

### Config.get(key[, default])

Get configuration value

```php
Config::get('key'); // 1
```

Using sub keys

> You can use many sub keys as you want. (e.g. 'key.sub1.sub2.sub3.sub...')

```php
Config::get('key.sub'); // 1
Config::get('key.sub2'); // 1
```

Using default value

```php
Config::get('key.sub3', 'default'); // 'default'
```

Get root configuration

```php
Config::get(); // array('key' => 1)
```

### Config.has(key)

Check if a configuration key exists

```php
Config::has('key'); // true
```

### Config.delete(key)

Remove a configuration key

```php
Config::delete('key'); // array()
```

### Config.isSystemConfig(key)

Check if key is a system configuration

```php
Config::isSystemConfig('system'); // true
Config::isSystemConfig('system.plugins'); // true
Config::isSystemConfig('key'); // false
```

### Config.clear()
Clear all configuration

```php
Config::clear(); // array()
```

### Config.reset()
Alias of `Config::clear()`

```php
Config::reset(); // array()
```

# Bootstrapper
 - Bootstrapper is a class that is used to load the environment and the configuration.

```php
use SkiddPH\Core\Bootstrapper;
```

### Bootstrapper.load(dir)
 - This loads the env variables
 - Looks for config.php in the directory and loads it
 - dir is the directory where the config.php and .env file is located

```php
Bootstrapper::load(__DIR__);
```

The main usage of load is to load the environment first and if you want to change the default plugin key you can do it after calling load() method.

```php
use SkiddPH\Core\Bootstrapper;
use SkiddPH\Plugin\Database\Database;

Bootstrapper::load(__DIR__);
Database::key('new_database_plugin_key');

Bootstrapper::init();
```
```php
// config.php
return [
    'new_database_plugin_key' => [
        'default' => [
            env('DEFAULT_DB_DSN'),
            env('DEFAULT_DB_USER'),
            env('DEFAULT_DB_PASS')
        ]
    ]
];
```

### Bootstrapper.init([dir])
 - If dir is set, it will load the .env and config.php file
 - Initializes the plugin configuration from the config.php file

```php
Bootstrapper::init(__DIR__);
```
