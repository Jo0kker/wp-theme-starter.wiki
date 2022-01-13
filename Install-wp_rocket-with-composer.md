# After install with composer 

## Update your config/application.php


```bash
/**
 * Plugins keys
 */
Config::define('WP_ROCKET_EMAIL', env('WP_ROCKET_EMAIL'));
Config::define('WP_ROCKET_KEY', env('WP_ROCKET_KEY'));
if (env('WP_ENV') === 'dev' || env('WP_ENV') === 'development') {
    define('WP_CACHE', false);
} else {
    define('WP_CACHE', true);
}
```

    
# In your .env
## Add
```
WP_ROCKET_EMAIL='administration@acti.fr'
WP_ROCKET_KEY='071b338c'
```