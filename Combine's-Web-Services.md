The consumption of Combine's Web Services, lives in the `AndrykVP\Rancor\API` namespace, and is responsible for retrieving information from the game's server, and storing that data in your database for use with your own APIs.

## Models
The Rancor packages uses instances of Laravel's `Illuminate\Database\Eloquent\Model` object, to create custom models for `Sector`, `System` and `Planet`.

Relationships are already defined in these models, so that you can access the collection object when you retrieve or query a model. For example:

```php
$sector = Sector::find(1);

dd($sector->systems->get());
```

In the example above, we're retrieving from the database, the Sector with `id` of `1` and then dumping the array of systems that belong to said sector, onto the screen.

To use any of these three Models in your php classes. Just add any of these lines near the top of your class file:

```php
use AndrykVP\Rancor\API\Sector;
use AndrykVP\Rancor\API\System;
use AndrykVP\Rancor\API\Planet;
```

For more information, read [Laravel's Documentation on Models](https://laravel.com/docs/7.x/eloquent).

## Queue
The Rancor package makes use of Laravel's Queue feature, to add processable API requests to the queue. This is achieved through a console command that takes a few parameters to retrieve information and store it in the database.

```bash
php artisan swc:sync galaxy --system
```

In this example. The command will retrieve a list of all the systems provided by Combine, and will dispatch a Job (see below) to process individual information for each system.

In order for this queue to work. It needs to be enabled in your Laravel installation. Please read [Laravel's Documentation on Queues](https://laravel.com/docs/7.x/queues) to learn how to enable it.

## Jobs
Jobs in the `Rancor\API` namespace exist so that consuming individual resources (such as a specific planet, or a specific vehicle) doesn't have a heavy toll on your server. By running queued jobs, you ensure that your requests run smoothly one by one, instead of bundling them all in a single request. For example, at the time of writing this wiki page, there were 5,731 planets in Combine's galaxy; attempting to process them all at once would throw a server error before you could store any information into your database.

By default, not all the information provided by Combine is stored in the database. However, you may modify this by modifying the way the Jobs parse the information. First you need to publish the Jobs to an accessible part of your app:

```bash
php artisan vendor:publish --tag=jobs
```

This command will create files in the folder `app/Jobs`, if it doesn't exist, it will create it. From there, you can edit whichever file you need to add functionality to.

Keep in mind that columns such as `system_id` or `sector_id` are used for defining a Model's relationship to another. Removing this, will reduce the functionality of the package or might even break the table structure.