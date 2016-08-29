# WebService::version

Show a specific version of a RIPE Database object. ([RIPE API Docs](https://github.com/RIPE-NCC/whois/wiki/WHOIS-REST-API-Version))

## Function description

```php
Object public function WebService::version ( Object $object, integer $version )
```

## Parameters

* **object**<br>
An RPSL object holding the object’s handle. 

* **version**<br>
The version number of the requested RPSL object. 

## Return value

Returns the requested RPSL object. This object is not the same as the one used as input. If the transport layer does not emit an Exception in an error case, it will return `false`.

## Exceptions

The transport layer may emit an appropriate exception if the request fails.

## Notes

The input object does not need to be valid as the only data used in this request is the object’s handle.

Object versions are not available for `Person` and `Role` objects.