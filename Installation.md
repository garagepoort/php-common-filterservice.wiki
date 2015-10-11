##### This guide will go through the step by step process of installing the filter service

- [Composer](#updating the composer.json)
- [Public assets](#public assets)

#### updating the composer.json
    
##### add dependency
    "bendani/php-common/filter-service": "dev-master"

##### add repository
    "repositories": [
     {
       "type": "vcs",
       "url": "https://github.com/garagepoort/php-common-filterservice.git"
     }
    ]

#### Public assets
##### add the following command to your composer post-update-cmd array. This will copy the assets for this package to your public directory.

    "post-update-cmd": [
      "php artisan asset:publish bendani/php-common/filter-service"
    ]