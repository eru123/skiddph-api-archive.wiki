### config(key[, value[, default]])

Safe access to the global configuration array.

```php
// Set a value
config('key.subkey', 'value');

// Get a value
$value = config('key.subkey');

// Get a value with a default
$value = config('key.subkey', null, 'default');
```

### pconfig(pluginkey[,key[, value[, default]]])

Plugin configuration. Works like config() but with a plugin prefix.

```php
// Set a value
pconfig('pluginkey', 'key.subkey', 'value');

// Get a value
$value = pconfig('pluginkey', 'key.sub');

// Get a value with a default
$value = pconfig('pluginkey', 'key.subkey', null, 'default');
```

### gsession(key[, value[, default]])

Global session. Works like config() but with a session prefix.

```php
// Set a value
gsession('user', ['name' => 'John Doe', 'id' => 1]);

// Get a value
$value = gsession('user'); // ['name' => 'John Doe', 'id' => 1]

// Get a value with a default
$value = gsession('user.fname', null, 'John'); // 'John'
```

### env(key[, default])
Alternative to `$_ENV` and `getenv`.
```php
// Get a value
$value = env('DEFAULT_DB_USER'); // 'root'

// Get a value with a default
$value = env('DEFAULT_DB_PORT', 3306); // 3306
```
