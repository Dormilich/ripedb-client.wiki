# WebService

A list of methods of the `WebService` object that may be useful when creating your API script.

## WebService::getResult

Return the (first) result object or `false` if the result set is empty.

```php
Object public function WebService::getResult ()
```

## WebService::getAllResults

Return an array of all result objects. Returns an empty array if there were no results.

```php
array public function WebService::getAllResults ()
```

## WebService::getErrors

Parse a response body for RIPE error messages.

```php
array public static function WebService::getErrors ( string $body )
```

## WebService::getPassword

Get the currently set password.

```php
string public function WebService::getPassword ()
```

## WebService::setPassword

Set the password. Only required for the `create()`, `update()`, and `delete()` methods and when you want/need to change the password after instantiation.

```php
WebService public function WebService::setPassword ( string $password )
```

## WebService::isProduction

Returns `true` if the web service is in production mode.

```php
boolean public function WebService::isProduction ()
```

## WebService::getEnvironment

Get the current environment name.

```php
string public function WebService::getEnvironment ()
```

## WebService::setEnvironment

Set the current environment by name. Safest way is to use the class constants 
`WebService::PRODUCTION` and `WebService::SANDBOX`.

```php
WebService public function WebService::setEnvironment ( string $environment )
```

## WebService::getObjectFromTemplate

Create an empty RIPE object (without type contraints) according to the the definitions as 
retrieved from the database. This may be useful if the RIPE DB version change has not yet made into the repository and the built-in object validation would fail the RIPE Database constraints.

```php
Object public function WebService::getObjectFromTemplate ( mixed $name )
```
