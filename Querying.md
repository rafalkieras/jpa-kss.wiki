# Querying

##JPQL

JPQL stands for Java Persistence Query Language and it is a platform-independent query language. It operates on the entity metamodel, not the database schema. It is very similiar to the SQL language.

### Dynamic queries

Created by the **createQuery** method of the EntityManager:

    entityManager.createQuery("from Employee").getResultList()

### Static queries

Defined as a named queries using either annotations or xml.

    @NamedQuery(name = "getNames", query = "select e.firstName from Employee e")

    <named-query name="getNames">
        <query>select e.firstName from Employee e</query>
    </named-query>

##Criteria query

    CriteriaBuilder cb = em.getCriteriaBuilder();
    CriteriaQuery<Employee> q = cb.createQuery(Employee.class);
    Root<Country> e = q.from(Employee.class);
    q.select(e);
    TypedQuery<Employee> typedQuery = em.createQuery(q);
    List<Employee> list = typedQuery.getResultList();