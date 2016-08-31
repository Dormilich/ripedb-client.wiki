The project creates a PHP implementation of the RPSL objects, which are used by other RIRs besides RIPE. Therefore it should be thought of how to make the base functionality (defining RPSL objects) generic (that would affect the code and location of the basic classes such as `Attribute` and `Object` without implying too much transformation logic).

What should be coded generically is the way attribute values are defined, validated, set, and get and therefore may even be split into a separate project so every specific project (e.g. RIPE targeted) would only have to extend the base classes.

Common candidate methods of `Attribute`

- isDefined
- isRequired
- isMultiple
- getType
- getValue / setValue / addValue
- getStringValue
- getRefType (at least RIPE declares what type a reference is)

Specific candidate methods used to aid the object serialization

- toArray (in preparation to JSON serialization)
- toXML (DOM DocumentFragments)
- toString (a plain text body for update-by-email)

It might be worth to check for a sensible Composite Pattern implementation.

Common candidate methods of `Object`

- getType
- getPrimaryKey[Value] / getPrimaryKeyName
- getAttribute
- setAttribute / addAttribute
- isValid

there should be a `__toString` method purely for visualisation (CLI)

Specific candidate methods

- toJSON (JSON as string)
- toXML (XML as string)
- toMail (a plain text body for update-by-email)

Implementation details of the `IteratorAggregate`, `Countable`, and `JsonSerialize` interfaces may vary for each RIR (subject to assessment). However the `ArrayAccess` interface may be left general.

Note: comments may be transmitted separately in a request