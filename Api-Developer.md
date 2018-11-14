- [Installation](#installation)
    - [Start Install](#start-install)
    - [Onesignal Install](#onesignal-install)
- [Development](#development)
    - [Protect routes with tokens](#protect-routes-with-tokens)
    - [Add new Api Clients](#add-new-api-clients)
    - [User Auth](#user-authentication)
    - [Response Transformers & Rate Limits & Api Versions](#response-transformers---rate-limits---api-versions)
    - [Notifications](#notifications)

## Installation

### Requirements

- Php 5.6.4+
- Sql Database
- [Composer](https://getcomposer.org/)

### Start Install

## Install via Docker

1 - Copy `docker.env` file as `.env` file

``cp .env.docker .env``

2 - Start docker services

``docker-compose up -d`` 

3 - Install php container depencies

``docker-compose exec php bash -c "cd /var/www/api && composer install" ``

4 - Add api values to your `.env` file

```
API_STANDARDS_TREE=vnd
API_DOMAIN=api-startup.yedincisenol.com # For example
API_VERSION=v1.0
API_NAME="Laravel Api Startup"
API_PREFIX=
```

5 - Create database and passport client for Api authenticate for first api client

```
docker-compose exec php bash -c "cd /var/www/api && php artisan migrate && php artisan passport:install --force"
```

Result:
```
Personal access client created successfully.
Client ID: 1
Client Secret: ShKAAPQBByO37poM0muXBM6Sc3Tl6CTNrl1N4z66
Password grant client created successfully.
Client ID: 2
Client Secret: pWgy0Vl3od4KICQ3OfMPBJTm1WGsWsdJAQ28r3nr

```

Continue at Install via Composer step 8

## Install via Composer

`` composer create-project yedincisenol/api-startup `` 

2 - Add api values to your `.env` file

```
API_STANDARDS_TREE=vnd
API_DOMAIN=api-startup.yedincisenol.com # For example
API_VERSION=v1.0
API_NAME="Laravel Api Startup"
API_PREFIX=
```

3 - Create database and database user and set `.env` file
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=database_name
DB_USERNAME=database_username
DB_PASSWORD=database_user_password
```

4 - Run migration for table generate
```
php artisan migrate
```

5 - Create Passport client for Api authenticate for first api client

```
php artisan passport:install --force
```

Result:
```
Personal access client created successfully.
Client ID: 1
Client Secret: ShKAAPQBByO37poM0muXBM6Sc3Tl6CTNrl1N4z66
Password grant client created successfully.
Client ID: 2
Client Secret: pWgy0Vl3od4KICQ3OfMPBJTm1WGsWsdJAQ28r3nr

```

 - Password grant client for offical clients
 - Personal access client for Thirt-Party clients 

8 - Configure your virtual server for access api domain

Sample config with Nginx and Proxy Pass
```
server {
   listen 80;
   server_name api-startup.yedincisenol.com;
   location / {
      proxy_pass_request_headers on;
      proxy_set_header host $host;
      proxy_pass http://127.0.0.1:8091$uri;
   }
}
```

9 - Test first endpoint and create first user via Postman
 - Method: `POST`
 - Url: `http://your-api-domain.com/v1.0/register`
 - Header: `client-id` : Your Client ID from passport install result
 - Header: `client-secret`: Your Client Secret from passport install result
 - Header: `Content-Type`: `application/x-www-form-urlencoded`
 - Body: `name`: New User name
 - Body: `email`: New Users email
 - Body: `password`: New Users password
 - Send the request
 - If you have 200 response code from request it's done!


10 - You have complete api installation!

11 - Let's start build amazing features!

### Onesignal Install

For complete Onesignal install you just need add Onesignal variables to `.env` file
```
ONESIGNAL_APP_ID=
ONESIGNAL_REST_API_KEY=
ONESIGNAL_AUTH_API_KEY=#optional
```

You can obtain these values from Onesignal project page.

## Development

### Protect routes with Token scopes

You can protect your endpoints with Token scopes. 

#### Define a token scope

For add new scopes, add values after `manage-devices` in `App\Providers\AuthServiceProvider`
```
Passport::tokensCan([
    'manage-devices' => 'Add - Remove - List users devices for notification',
]);
```
Add middleware in route row

Open `routes/api.php`
Add scope middleware your route row, like this example
```
$api->group(['middleware' => ['auth:api', 'scope:manage-devices'],
    'prefix' => 'self', 'namespace'=> 'User'], function($api){
        $api->resource('device', 'DeviceController');
});
```

In this example, your user access token has `manage-devices` scope, then access `self/device` endpoint. 
If have not, request returns scope error.

For more information please visit [Laravel Passport Token Scopes](https://laravel.com/docs/5.4/passport#token-scopes)

### Add new Api Clients

For ad new Api clients and more documentation you can visit [Offical Laravel Passport Page](https://laravel.com/docs/5.4/passport#personal-access-tokens)

### User authentication
For more info about Auser Auth please wisit [oAuth2 Server](https://github.com/thephpleague/oauth2-server) page

### Response Transformers & Rate Limits & Api Versions
All endpoints protect with [Rate Limiting](https://github.com/dingo/api/wiki/Rate-Limiting). In default one ip send max
`200` request in `5` minutes. Over the limit, web services return `500` error.

You can change the values in `routes/api.php` file, `version` section.

- `limit` : Request limit
- `expires` : Limit expire time (minute).


All transformers locate in `app/Transformers` folder. You can add new transformers for new models. 
For more info about response transformers you can visit [Transformers](http://fractal.thephpleague.com/transformers/) documentation.

### Notifications
- For send notification you can use `notification` function in `app/helpers.php` page

For more info about notifications you can visit [Laravel Onesignal](https://github.com/berkayk/laravel-onesignal) page