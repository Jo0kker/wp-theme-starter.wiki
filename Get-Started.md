Welcome to the wp-theme-starter wiki!

# Install theme

--> Recommended installing theme in bedrock project 

## Folder install

1. Download file or release
2. Place it in web/app/themes/
3. In your theme make -> `composer install` (installing timber & phpunit)
4. Rename theme name in style.css

## Require dep

In your base project 
NEED REQUIRE ->
* `johnbillion/extended-cpts` (script to install custom post type / taxo)
* Add repositories for ACF
```{
    {
      "type": "package",
      "package": {
        "name": "advanced-custom-fields/advanced-custom-fields-pro",
        "version": "5.9.6",
        "type": "wordpress-plugin",
        "dist": {
          "type": "zip",
          "url": "https://connect.advancedcustomfields.com/index.php?a=download&p=pro&k={%ACF_PRO_KEY}&t={%version}"
        },
        "require": {
          "composer/installers": "^1.10",
          "ffraenz/private-composer-installer": "5.0.1"
        }
      }
    }
```
* Add you ACF_PRO_KEY in your .env
* install `advanced-custom-fields/advanced-custom-fields-pro`

For useful plugin -> [WIP](www.google.fr)