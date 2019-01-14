Some of the following Use Cases may be amenable to interoperability by defining protocols.

# Use Case: Defining a schema and attaching it to an object

## Common solutions

* Schema defined as class variables in a class
* Schema defined as a dictionary
* Schema defined as a Schema object

# Use Case: Transform an object

An object can be transformed from an internal to one or more external representations. 

## Examples

* SqlAlchemy: To and from SQL
* Django Models: To and from SQL
* Marshmallow: To and from Python dicts, JSON
* Graphene: To and from GraphQL 

# Use Case: Validate an object

An object in _internal form_ can be dynamically validated to conform to a schema. Note: Validating an external representation is the _Transform an object_ Use Case. 

# Use Case: Form Generation and Validation

## Examples

* Django Models: HTML forms





