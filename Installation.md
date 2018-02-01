To install this package you will need:
* PHP ^7.0

You must then modify your composer.json file and run composer update to include the latest version of the package in your project.

    "require": {
        "edwinwong90/larasang": "dev-master"
    }

## Laravel
Artisan command

    php artisan vendor:publish --provider="Edwinwong90\Larasang\LarasangServiceProvider"

Edit your config/app.php in the array providers, add in these 3 lines of services

        ...

        Edwinwong90\Larasang\LarasangServiceProvider::class,
        Edwinwong90\Larasang\ResponseMacroServiceProvider::class,
        Edwinwong90\Larasang\EventServiceProvider::class,
    ],


Edit your app/Providers/RouteServiceProvider.php

    public function boot()
    {
        \Edwinwong90\Larasang\Larasang::routes();

        parent::boot();
    }

And that's it, you are good to go :)