# Attribute

A list of methods of the `Attribute` object that may be useful when creating your API script.

## Attribute::getName()

Gets the name of the attribute.

```php
string public function Attribute::getName ()
```

## Attribute::isDefined()

Returns `true` if the attribute is not empty, i.e. it has (at least) one value set. 

```php
boolean public function Attribute::isDefined ()
```

## Attribute::isRequired()

Returns `true` if the attribute is mandatory (as defined in the RIPE DB documentation). 

```php
boolean public function Attribute::isRequired ()
```

## Attribute::isMultiple()

Returns `true` if the attribute allows multiple values. 

```php
boolean public function Attribute::isMultiple ()
```

## Attribute::getValue()

Gets the value(s) of this attribute. If the attribute is empty, it will return `NULL`, otherwise it will return a string for single-type attributes and an array of strings for multiple-type attributes. 

```php
mixed public function Attribute::getValue ( [ integer $index ] )
```

The **index** parameter is available as of version 1.1 and allows to directly access the specified value from the value list. This parameter is ignored for single-type attributes.
Before version 1.1 the attribute value may also be an `AttributeValue` object for certain attributes, although this object can be stringified.

## Attribute::setValue()

Sets the value(s) of this attribute. Any previously set values are discarded before setting the new values. Valid data types for the input are `true`, `false`, scalar values, stringifiable objects, and RPSL objects (the latter only make sense as of version 1.1). Multiple-type attributes also allow an array of the aforementioned data types. Throws an `InvalidDataTypeException` if the input has an unsupported type or an `InvalidValueException` if the value’s validation (when applied) fails.

```php
Attribute public function Attribute::setValue ( mixed $value )
```

Note: `AttributeValue` objects are also acceptable, but their use is only for internal purposes. 

## Attribute::addValue()

Add a value to this attribute. Valid data types for the input are `true`, `false`, scalar values, stringifiable objects, and RPSL objects (the latter only make sense as of version 1.1). Multiple-type attributes also allow an array of the aforementioned data types. Throws an `InvalidDataTypeException` if the input has an unsupported type or an `InvalidValueException` if the value’s validation (when applied) fails.

```php
Attribute public function Attribute::addValue ( mixed $value )
```

Note: `AttributeValue` objects are also acceptable, but their use is only for internal purposes. 

## Attribute::getAllValues()

Gets the raw value(s) of this attribute. If the attribute is not defined, it will return an empty array. As of version 1.1 the array consists only of `AttributeValue` objects, before that it includes strings as well.

```php
array public function Attribute::getAllValues ()
```

## Attribute::getValueObject() [version ≥ 1.1]

Gets the value(s) of this attribute as `AttributeValue`. If the attribute is empty, it will return `NULL`, otherwise it will return an object for single-type attributes and an array of objects for multiple-type attributes. The **index** parameter allows to directly access the specified value object from the value list.

```php
mixed public function Attribute::getValueObject ( [ integer $index ] )
```

Accessing a value object is useful when you
- want to access _value_ and _comment_ separately
- want to fetch a referenced object

```php
$mnt = new Mntner('TEST-DBM-MNT');

$mnt = $ripe->read($mnt);

// admin-c is a required attribute, so it will have at least one value
// and it could be a Role or a Person so the PK alone doesn’t help
$admin = $mnt->getAttribute('admin-c')->getValueObject(0);

$admin_c = $ripe->read( $admin->object() );

// echoes the role name or the person name
echo $admin_c[ $admin_c->getType() ];
```

## count & foreach [version ≥ 1.1]

With `count()` you can determine the total number of values in this attribute. 

You can use `foreach()` to loop over all non-empty values (not considering comments).
