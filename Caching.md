#Caching

##First level cache

Persistence context act as a first level cache for entities. It is associated with every EntityManager instance and it cannot be disabled.

To check if the instance is associated with the current persistence context you can use [EntityManager#contains](https://docs.oracle.com/javaee/6/api/javax/persistence/EntityManager.html#contains(java.lang.Object)) method.

To remove the entity from the first level cache you can use [EntityManager#detach](https://docs.oracle.com/javaee/6/api/javax/persistence/EntityManager.html#detach(java.lang.Object)) method. This will cause that the entity will not be managed by the EntityManager.

##Second level cache

##Query cache 