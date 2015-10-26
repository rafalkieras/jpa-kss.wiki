#Exceptions

All instances of PersistenceException except for instances of **NoResultException**, **NonUniqueResultException**, **LockTimeoutException**, and **QueryTimeoutException** will cause the current transaction, if one is active, to be marked for rollback.