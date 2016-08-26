# WebService::create

Create an object in the RIPE database. ([RIPE API Docs](https://github.com/RIPE-NCC/whois/wiki/WHOIS-REST-API-Create))

## Function description

```php
Object public function WebService::create ( Object $object )
```

## Parameters

* **object**<br>
A valid RPSL object. 

## Return value

Returns the created RPSL object. This object is not the same as the one used as input. If the transport layer does not emit an Exception in an error case, it will return `false`.

## Exceptions

If the passed in object is not valid, the JSON serialiser will emit an `IncompleteRPSLObjectException`. Additionally, the transport layer may emit an appropriate exception if the request fails.

## Notes

In case the WHOIS API returns with an error code, the used transport layer should emit an Exception.

If the `source` attribute is not set, the web service will set it according to the current mode.

## Examples

```php
<?php

use Dormilich\WebService\RIPE\WebService;
use Dormilich\WebService\RIPE\RPSL\Person;
use Dormilich\WebService\RIPE\Exceptions\RPSLException;
// using Guzzle 6 as transport layer
use GuzzleHttp\Exception\BadResponseException;

try {
	$ripe = ... // web service setup

	// create an RPSL object
	// you can pass a custom handle to the constructor
	// for the Person and Role objects
	$paul = new Person;

	// setting attributes using array style
	$paul['person'] = 'Pauleth Palthen';

	$paul['address'] = [
		'Singel 258',
		'Amsterdam',
	];

	// setting attributes using chained methods
	$paul
		->addAttribute('phone', '+31-1234567890')
		->addAttribute('email', 'noreply@ripe.net')
		->addAttribute('mnt-by', 'OWNER-MNT')
	;

	// create the object in the RIPE DB
	$paul = $ripe->create($paul);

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