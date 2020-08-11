# API Authentication
The Rancor package makes use of an API authentication middleware to authorize a user in almost all of the endpoints provided. For this, it is necessary that your Laravel application uses a middleware for this. However, Rancor is agnostic to the implementation of this, so you can use the basic system used in Laravel 6 and below, the newer official package [Sanctum](https://laravel.com/docs/7.x/sanctum), or a custom one. You will need to set your middleware in the `config/rancor.php` file that is automatically published when you install it.

## Basic
A basic API Authentication, as was used in Laravel 6 and below, was to have an `api_token` column in the Users table.  You can read more about it in [Laravel's Documentation](https://laravel.com/docs/6.x/api-authentication). Set this middleware with this line of code in your `config/rancor.php` file

```php
'middleware' => 'auth:api',
```

When using this authentication system, you will need to ensure that every `HttpRequest` to Rancor's API endpoints passes the user's token. This is explained in the documentation as well.

## Sanctum
This is an official package provided in Laravel 7 that handles API tokenization better than the basic system. You will need to setup Sanctum on your own by following the instructions in its [documentation](https://laravel.com/docs/7.x/sanctum), and then setting the middleware in your `config/rancor.php` file to this:

```php
'middleware' => 'auth:sanctum',
```

Because Sanctum uses Stateful API requests, sending `HttpRequests` to Rancor's API endpoints from the same domain as your Laravel project, will use the site's cookies to authenticate the logged in user. You will not need to pass the user's token unless you're making cross-site requests, but this is a breeze to set up with Sanctum. This is explained in Sanctum's documentation as well.

# User Traits
## Permissions
Rancor's API endpoints make use of custom policies for each of the models provided by the package, to authorize incoming requests from users and verify if they are allowed to perform certain actions such as creating ranks, editing news articles, uploading XML scans, etc. This is achieved by the custom Auth system in Rancor. Because of this, it is necessary to add the `HasPriv` trait to your `User` model, generally found in `app/User.php`

```php
<?php

namespace App;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use AndrykVP\Rancor\Auth\Traits\HasPrivs;

class User extends Authenticatable
{
    use Notifiable, HasPrivs;
}
```

As you can see, we're importing the `AndrykVP\Rancor\Auth\Traits\HasPrivs` class in our `User` model, and adding it to the class traits, so that we can perform the API Authentication in the future.

## Faction
The Rancor package is oriented to groups/factions/NFGs that implement a rank system, and comes with `Faction`, `Department` and `Rank` models that make it easy to create such system. By using the `FactionMember` trait in your `User` model, you make sure to establish the Laravel relationship. This is mandatory for use of the IDGen feature of the Rancor package.

```php
<?php

namespace App;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use AndrykVP\Rancor\Faction\Traits\FactionMember;

class User extends Authenticatable
{
    use Notifiable, FactionMember;
}
```

As you can see, we're importing the `AndrykVP\Rancor\Faction\Traits\FactionMember` class in our `User` model, and adding it to the class traits, so that there is a ManyToOne relationship to Rancor's `Rank` model.

# Migrations and Seeds
## Migrations
The `FrameworkServiceProvider` authomatically loads migrations to your Laravel container upon registration of the package (which is auto-discovered in Laravel 7), therefore you don't need to publish them to your database folder. However you will need to run the migration command, in order to run them from Rancor's package.

```bash
php artisan migrate
```

The migrations loaded are as follows:

- CreateFactionsTable
- CreateDepartmentsTable
- CreateRanksTable
- CreatePermissionsTable
- CreateRolesTable
- CreateRoleUserTable
- CreatePermissiblesTable
- CreateArticlesTable
- AlterUsersTable

These are pretty self explanatory. The only one that conflicts with the default tables provided by Laravel is `AlterusersTable`, which adds the following columns to the table: `avatar`, `biography`, `rank_id` and `last_login`. On a fresh installation of Laravel 7, this will not cause any issues, but if you have modified the migrations for the Users table nad you run into problems with this, you will need to manually add these columns. 

## Seeds

Additional to Migrations, Rancor also comes with seeds that are automatically published to your `database/seeds` folder. These are:

- PermissionSeeder
- RoleSeeder

The `PermissionSeeder` class adds 33 permissions to the database, which are necessary for Rancor's API endpoint authorizations, as they are hard-coded into the package's Policies. You may choose to add more permissions as your project requires, but these 33 permissions should not be touched.

The `RoleSeeder` class creates a `SuperAdmin` role and assigns it all the permissions. Roles aren't mandatory anywhere, so you may remove or add any role freely.

# Events and Listeners

Version 1.2.0 introduced the Audit module, that allows the Laravel app to create logs in database of important changes. At this version, this includes changing a User's rank, filling the User's `last_login` column, as well as logging the IP addresses of Users when they register and login, to be able to report multis to Combine's admins.

In order to use the included events and Listeners, you need to run migrations again (see above) to add the two necessary tables to your database. Then head over to the `App\Providers\EventServiceProvider` to make sure it looks like this:

```php
<?php

namespace App\Providers;

use Illuminate\Auth\Events\Registered;
use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Listeners\SendEmailVerificationNotification;
use Illuminate\Foundation\Support\Providers\EventServiceProvider as ServiceProvider;
use Illuminate\Support\Facades\Event;
use AndrykVP\Rancor\Auth\Listeners\UserLastLogin;
use AndrykVP\Rancor\Audit\Events\RankChange;
use AndrykVP\Rancor\Audit\Listeners\UserLoginIP;
use AndrykVP\Rancor\Audit\Listeners\UserRegisteredIP;
use AndrykVP\Rancor\Audit\Listeners\UserRank;

class EventServiceProvider extends ServiceProvider
{
    protected $listen = [
        Registered::class => [
            SendEmailVerificationNotification::class,
            UserRegisteredIP::class,
        ],
        Login::class => [
            UserLoginIP::class,
            UserLastLogin::class,
        ],
        RankChange::class => [
            UserRank::class,
        ]
    ];
}
```

After this, you can make use of the route `/audit/users/{id}` or `/audit/ips/{id}` to get a full log of relevant changes for the specified User id.