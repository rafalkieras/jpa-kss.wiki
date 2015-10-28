#Gotchas

##Property access type

Getters with side effects will result in update queries.

##Bulk updates
 
##N+1 Problem

##Merging 

##EntityTransaction

It is not possible to control JTA transactions via EntityTransaction interface (unlike Hibernate's Transaction interface). [EntityManager#getTransaction](https://docs.oracle.com/javaee/6/api/javax/persistence/EntityManager.html#getTransaction())

##Batch processing

JPA needs to be carefully used for batch processing. You may encounter memory issues (OOM exceptions) when processing a lot of objects in one session. This is because all objects will be cached and tracked by the EntityManager and its persistence context. [Batch processing in Hibernate](https://docs.jboss.org/hibernate/orm/4.0/devguide/en-US/html/ch04.html)

##Refreshing entity state

The refresh operation of the EntityManager interface is the only way to make a managed entity up to date with the database.

##Transaction rollback

Transaction rollback causes all pre-existing managed instances and removed instances to become detached.