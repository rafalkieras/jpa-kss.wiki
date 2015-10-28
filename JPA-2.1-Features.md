#JPA 2.1 Features

## Stored procedures

New interface for controlling stored procedure execution added: [StoredProcedureQuery](https://docs.jboss.org/hibernate/jpa/2.1/api/javax/persistence/StoredProcedureQuery.html)

## Attribute converters

[AttributeConverter](https://docs.jboss.org/hibernate/jpa/2.1/api/javax/persistence/AttributeConverter.html) interface provides a functionality to transform an attribute between database representation and Java representation.

Two types of usage:
* autoapply
* explicitly on the field/property of an entity with @Convert annotation

## Schema generation

## CDI support for entity listener

## Programmatic named queries