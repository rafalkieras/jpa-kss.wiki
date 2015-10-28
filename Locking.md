#Locking

## Lock types

All supported lock types are specified in the [LockModeType](https://docs.oracle.com/javaee/7/api/javax/persistence/LockModeType.html) enum.

### Pessimistic

* PESSIMISTIC_READ
* PESSIMISTIC_WRITE
* PESSIMISTIC_FORCE_INCREMENT

### Optimistic

* OPTIMISTIC, same as READ
* OPTIMISTIC_FORCE_INCREMENT, same as WRITE