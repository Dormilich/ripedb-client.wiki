# WebService::delete

Deletes an object from the RIPE Database. ([RIPE API Docs](https://github.com/RIPE-NCC/whois/wiki/WHOIS-REST-API-Delete))

## Function description

```php
Object public function WebService::delete ( Object $object [ , $reason = null ] )
```

## Parameters

* **object**<br>
An RPSL object holding the object’s handle. 

* **reason**<br>
A text explaining the reason for deleting this object. 

## Return value

Returns the deleted RPSL object. This object is not the same as the one used as input. If the transport layer does not emit an Exception in an error case, it will return `false`.

## Exceptions

The transport layer may emit an appropriate exception if the request fails.

## Notes

The input object does not need to be valid as the only data used in this request is the object’s handle.

If you omit the handle when instantiating `Role` or `Person` objects, the API will respond with a 404 error as the default handle for these objects does not exist.

## Example

```php
<?php

use Dormilich\WebService\RIPE\WebService;
use Dormilich\WebService\RIPE\RPSL\Person;
// using Guzzle 6 as transport layer
use GuzzleHttp\Exception\BadResponseException;

try {
	$ripe = ... // web service setup

	// create the RPSL object with its handle
	$paul = new Person('PP1-RIPE');

	// delete the object in the RIPE DB
	$paul = $ripe->delete($paul);

	// display result as text summary
	printf('The object [%s] for %s has been deleted', 
		$paul->getPrimaryKey(), $paul['person']);
}
catch (BadResponseException $e) {
	$errors = WebService::getErrors($e->getResponse()->getBody()));
}
```