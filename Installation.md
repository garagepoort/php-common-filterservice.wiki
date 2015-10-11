##### This guide will go through the step by step process of implementing the service wizard

- [Composer](#updating the composer.json)
- [Provider](#provider)
- [Public assets](#public assets)

#### updating the composer.json
    
##### add dependency
    "bendani/php-common/wizard-service": "dev-master"

##### add repository
    "repositories": [
     {
       "type": "vcs",
       "url": "https://github.com/garagepoort/php-common-wizardservice.git"
     }
    ]

#### Provider
##### Add the Bendani\PhpCommon\WizardService\Providers\WizardServiceProvider to your provider array in the app.php file
    
    'providers' => array(
		...
		'Bendani\PhpCommon\WizardService\Providers\WizardServiceProvider',
	),

#### Public assets
##### add the following command to your composer post-update-cmd array. This will copy the assets for this package to your public directory.

    "post-update-cmd": [
      "php artisan clear-compiled",
      "php artisan optimize",
      "php artisan asset:publish bendani/php-common/wizard-service"
    ]