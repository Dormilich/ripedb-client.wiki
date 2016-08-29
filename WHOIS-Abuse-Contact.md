# WebService::abuseContact

Lookup abuse contact email for an internet resource (IPv4 address, range or prefix, IPv6 address or prefix, AS number). ([RIPE API Docs](https://github.com/RIPE-NCC/whois/wiki/WHOIS-REST-API-abuse-contact))

## Function description

```php
string public function WebService::abuseContact ( mixed $value )
```

## Parameters

* **value**<br>
Either an IP address or an `Inetnum`, `Inet6num`, or `AutNum` object holding the object’s handle. 

## Return value

Returns the configured email address for the requested object. If the response does not contain the abuse contact it will return `false`.

## Exceptions

If the argument is not an IP address or RPSL object, it will throw an `InvalidValueException`. Additionally, the transport layer may emit an appropriate exception if the request fails.

## Notes

An input object does not need to be valid as the only data used in this request is the object’s handle. Using an RPSL object other than the mentioned types will not cause an immediate error, but the request is likely to fail.