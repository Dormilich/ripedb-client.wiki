# WebService::search

Offers the well-known whois search via a rest-like interface. ([RIPE API Docs](https://github.com/RIPE-NCC/whois/wiki/WHOIS-REST-API-Search))

## Function description

```php
integer public function WebService::search ( string $value [, array|string $params ] )
```

## Parameters

* **value**<br>
The search value to query the RIPE Database for. 

* **params**<br>
RIPE Database query flags. The query flags may be passed as a (nested) array of flags or as URL query string. ([RIPE Query Reference](https://www.ripe.net/manage-ips-and-asns/db/support/documentation/ripe-database-query-reference-manual))

## Return value

Returns the number of returned results. 

The search results are available through the `getAllResults()` method.

## Exceptions

The transport layer may emit an appropriate exception if the request fails.

## Notes

If the query flags are passed as query string, make sure to **not** use PHP’s bracket syntax.