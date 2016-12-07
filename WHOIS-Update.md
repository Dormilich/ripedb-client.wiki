# WebService::update

Updates an existing object in the RIPE Database. ([RIPE API Docs](https://github.com/RIPE-NCC/whois/wiki/WHOIS-REST-API-Update))

## Function description

```php
Object public function WebService::update ( Object $object )
```

## Parameters

* **object**<br>
A valid RPSL object. 

## Return value

Returns the updated RPSL object. This object is not the same as the one used as input since the `last-modified` attribute comes from the RIPE database. If the transport layer does not emit an Exception in an error case, it will return `false`.

## Exceptions

If the passed in object is not valid, the JSON serialiser will emit an `IncompleteRPSLObjectException`. Additionally, the transport layer may emit an appropriate exception if the request fails.

## Notes

Be aware that the object is updated as a whole, so it doesn’t suffice to set only the fields to be changed! Therefore you should always fetch a fresh copy of the object from the RIPE database using the *unfiltered* option (which is the default fetch option).

## Example

```php
<?php

use Dormilich\WebService\RIPE\WebService;
use Dormilich\WebService\RIPE\RPSL\Person;
use Dormilich\WebService\RIPE\Exceptions\RPSLException;
// using Guzzle 6 as transport layer
use GuzzleHttp\Exception\BadResponseException;

try {
	$ripe = ... // web service setup

	// create the RPSL object with its handle
	$paul = new Person('PP1-RIPE');

	// fetch the object from the RIPE DB
	$paul = $ripe->read($paul);

	// add a value to a multiple attribute
	$paul->addAttribute('address', 'Netherlands');

	// update the object in the RIPE DB
	$paul = $ripe->update($paul);

	// display result as text summary
	echo $paul;
}
catch (RPSLException $e) {
	// errors regarding the setup of the RIPE object
	// e.g. missing a required attribute
}
catch (BadResponseException $e) {
	$errors = WebService::getErrors($e->getResponse()->getBody()));
}
```