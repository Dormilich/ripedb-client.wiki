# WebService::versions

Lists all versions of RIPE Database object, including the date and operation for each version. ([RIPE API Docs](https://github.com/RIPE-NCC/whois/wiki/WHOIS-REST-API-Versions))

## Function description

```php
array public function WebService::versions ( Object $object )
```

## Parameters

* **object**<br>
An RPSL object holding the object’s handle. 

## Return value

Returns an array consisting of the object’s revision number as array key and the modification date followed by the modification type. If the transport layer does not emit an Exception in an error case, it will return `false`.

## Exceptions

The transport layer may emit an appropriate exception if the request fails.

## Notes

The input object does not need to be valid as the only data used in this request is the object’s handle.

Object versions are not available for `Person` and `Role` objects.