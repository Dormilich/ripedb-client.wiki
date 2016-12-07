# Object

A list of methods of the `Object` object that may be useful when creating your API script.

## Object::getAttribute()

Returns the specified `Attribute` object. Throws an `InvalidAttributeException` if there is no such attribute in the RPSL object.

```php
Attribute public function Object::getAttribute ( string $name )
```

## Object::setAttribute()

Sets the value(s) for the specified attribute. Acceptable values are scalar values, RPSL objects (as of version 1.1) and arrays thereof (multiple-type attributes only). Any previously set values are discarded before setting the new values. Throws an `InvalidDataTypeException` if the input has an unsupported type or an `InvalidValueException` if the value’s validation (when applied) fails.

```php
Object public function Object::setAttribute ( string $name, mixed $value )
```

Passing `NULL` as value deletes the currently set values.

## Object::addAttribute()

For multiple-type attributes this method appends the new value(s) to the existing ones. For single-type attributes it replaces the existing value. For the value input the same restrictions as for `setAttribute()` apply.

```php
Object public function Object::addAttribute ( string $name, mixed $value )
```

Passing `NULL` as value has no effect at all.

## Array Access

`Object` implements the `ArrayAccess` interface so you can get, set, and delete attribute values directly.

- with `isset()` you test if an attribute is contained in the RPSL object definition, but not if it has been assigned a value.
- getting an attribute value yields the same result as the `getValue()` method of the `Attribute` object, that is `NULL`, a string or an array of strings
- setting an attribute value calls the object’s `setAttribute()` method
- `unset()` deletes an attribute’s values. Additionally it does not throw an exception if that attribute does not exist

```php
$person = new Person('JD190-RIPE');

// isset
isset($person['mnt-by']);  // true
isset($person['inetnum']); // false

// set
$person['person'] = 'John Doe';
$person['address'] = ['Singel 258', 'Amsterdam'];

// get
$name = $person['person'];

// unset
unset($person['person']);
```

## count & foreach

You can use `count()` and `foreach()` directly on an RPSL object. This will count (resp. cycle through) the defined attributes of the object.

```php
$person = new Person('JD190-RIPE');

$person['person'] = 'John Doe';
$person['address'] = ['Singel 258', 'Amsterdam'];

count($person); // 3

foreach ($person as $attr) {
    echo $attr->getName(), PHP_EOL; // person, address, and nic-hdl
}
```

## Object::isValid()

Tests if all required attributes are defined (have a value).

```php
boolean public function Object::isValid ()
```

## Object::checkValidity() (version ≥ 1.1)

Throws an `IncompleteRPSLObjectException` on the first required attribute that is not defined.

```php
void public function Object::checkValidity ()
```

## JSON & XML

Each RPSL object can be converted into the JSON or XML format required for the RIPE WHOIS REST API. 

- For JSON the object can be directly passed to `json_encode()`. However, as exceptions don’t make it through that call, you need to check the validity of the object beforehand.
- For XML you need to call the `toXML()` method. Mind that this call includes a validity check.
- Extra: You can convert the object into an array by calling `toArray()`. Mind that this call includes a validity check as well.

## other available methods

Most of these methods are used internally, but can be used to enhance the HTML (forms) that displays the object’s data.

```php
string public function Object::getPrimaryKey ()
```
Gets the primary key value of this object. 

```php
string public function Object::getPrimaryKeyName ()
```
Gets the name of the attribute that serves the primary key. For `Route` and `Route6` this will report _route_ resp. _route6_, although the primary key includes the _origin_ attribute as well.

```php
string public function Object::getType ()
```
Gets the type of the object. This is closely related to the object’s class name and both can be converted into each other. It’s main use is to build the request URL for the web service.

```php
array public function Object::getAttributeNames ( [ boolean $includeGenerated = false ] )
```
Gets a list of all attribute names of that object. Per default this excludes the names for generated attributes.
