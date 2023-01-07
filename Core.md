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
