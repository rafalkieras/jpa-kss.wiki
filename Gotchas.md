#Gotchas

##Property access type

Getters with side effects will result in update queries.

##Bulk updates


 
##N+1 Problem

##Merging 

##EntityTransaction

It is not possible to control JTA transactions via EntityTransaction interface (unlike Hibernate's Transaction interface). [EntityManager#getTransaction](https://docs.oracle.com/javaee/6/api/javax/persistence/EntityManager.html#getTransaction())

##Batch processing



##Refreshing entity state

The refresh operation of the EntityManager interface is the only way to make a managed entity up to date with the database.

##Transaction rollback

Transaction rollback causes all pre-existing managed instances and removed instances to become detached.