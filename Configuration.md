#Configuration

**PersistenceUnit** - A persistence unit defines a set of all entity classes that are managed by EntityManager instances in an application. This set of entity classes represents the data contained within a single data store.

**PersistenceContext** - set of entities such that for any persistent identity there is a unique entity instance. Within a persistence context, entities are managed. The EntityManager controls their lifecycle, and they can access datastore resources.

**EntityManager** - the EntityManager API is used to create and remove persistent entity instances, to find entities by their primary key, and to query over entities. Each instance is associated with a persistence context. EntityManager is not thread-safe.

**EntityManagerFactory** - the interface used to create EntityManager instances. Creation of EntityManagerFactory is costly so it is supposed to be in the application scope. EntityManagerFactory is thread-safe.

## persistence.xml

In order to configure 

## orm.xml

## Java SE environment

## Java EE environment
