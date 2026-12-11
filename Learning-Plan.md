![54810-nature-mountain-lake-Moraine_Lake-Canada](https://github.com/user-attachments/assets/86fabb46-d6ab-456b-823f-5332e6f2172d)

***

Open lessons by order, then check the added links to start on.

[Check the references section](https://github.com/muhamed-hassan/orm-using-jpa/wiki#references) to get more information about the required topics.

Happy learning 😉

***

### Lessons:

* Lesson 1
  - [What is JPA?](https://en.wikipedia.org/wiki/Jakarta_Persistence?)
  - [What is ORM?](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping)

* Lesson 2
  - Mapping DB tables into java classes -> (Annotation based mapping is **preferred** because of its simplicity)
    - [Table](https://en.wikipedia.org/wiki/Table_(database)) => [@Table](https://docs.oracle.com/javaee/7/api/javax/persistence/Table.html), [@Entity](https://docs.oracle.com/javaee/7/api/javax/persistence/Entity.html)
      - [Primary key](https://en.wikipedia.org/wiki/Primary_key) => [@Id](https://docs.oracle.com/javaee/6/api/javax/persistence/Id.html), [@GeneratedValue](https://docs.oracle.com/javaee/7/api/javax/persistence/GeneratedValue.html)(strategy = GenerationType.IDENTITY)
      - Basic attributes => [@Column](https://docs.oracle.com/javaee/7/api/javax/persistence/Column.html)
        - [Mappings between MySQL and Java data types](https://github.com/muhamed-hassan/orm-using-jpa/wiki/Mappings-between-MySQL-and-Java-data-types)
      - Embeddables => [@Embeddable](https://docs.oracle.com/javaee/7/api/javax/persistence/Embeddable.html), [@Embedded](https://docs.oracle.com/javaee/7/api/javax/persistence/Embedded.html) 
      - Handling calculated fields or non persistent fields by using [@Transient](https://docs.oracle.com/javaee/7/api/javax/persistence/Transient.html)
      - Make each element unique in a collection using its identifier (id field)
        - Add the identifier into [equals()](https://docs.oracle.com/javase/8/docs/api/java/util/Objects.html#equals-java.lang.Object-java.lang.Object-) and [hashcode()](https://docs.oracle.com/javase/8/docs/api/java/util/Objects.html#hash-java.lang.Object...-)
    - [Relationship](https://en.wikipedia.org/wiki/Relation_(database)) -> (Unidirectional association usage is **preferred** because of its low overhead and it covers most of use cases based on your design. DO NOT FUCKEN [OVER-ENGINEER](https://en.wikipedia.org/wiki/Overengineering) anything, follow [KISS](https://en.wikipedia.org/wiki/KISS_principle) as much as you can)
      - [Foreign key](https://en.wikipedia.org/wiki/Foreign_key)
      - Association types
        - Mapping of many-to-one-relationship (Those annotations are added at the owning entity side where the fk resides):
          -  [@ManyToOne](https://docs.oracle.com/javaee/7/api/javax/persistence/ManyToOne.html), 
          - [@JoinColumn](https://docs.oracle.com/javaee/6/api/javax/persistence/JoinColumn.html)(name = "fk", referencedColumnName = "pk") 
        - Mapping of many-to-many-relationship [bridge table]
          - [@ManyToMany](https://docs.oracle.com/javaee/7/api/javax/persistence/ManyToMany.html), 
          - [@JoinTable](https://docs.oracle.com/javaee/7/api/javax/persistence/JoinTable.html)( name = "<NAME_OF_THE_JOIN_TABLE>", joinColumns = @JoinColumn(name = "<FK_TO_THE_1ST_TABLE>", referencedColumnName = "<ID_OF_THE_1ST_TABLE>"), inverseJoinColumns = @JoinColumn(name = "<FK_TO_THE_2ND_TABLE>", referencedColumnName = "<ID_OF_THE_2ND_TABLE>") )
    - Inheritance mapping strategy 
      - Joined Table (InheritanceType.JOINED)
        - The base class and all the subclasses have their own database tables and fetching a subclass entity requires a join with the parent table as well.
        - Parent class is an abstract one that is annotated with [@Inheritance](https://docs.oracle.com/javaee/7/api/javax/persistence/Inheritance.html)(strategy = InheritanceType.JOINED)
        - Children classes are concrete ones that are annotated with [@PrimaryKeyJoinColumn](https://docs.oracle.com/javaee/7/api/javax/persistence/PrimaryKeyJoinColumn.html)(name = "child_id that refers to the PK of the parent in a form of FK")

* Lesson 3
  - What is JPQL?
    - Query structure
      - SELECT
        - ```
          SELECT ... 
          FROM ...
          [WHERE ...]
          [GROUP BY ...] 
          [HAVING ...]
          [ORDER BY ...]
          ``` 
      - UPDATE
        - ```
          UPDATE ... 
          SET ... 
          [WHERE ...]
          ```
      - DELETE
        - ```
          DELETE FROM ... 
          [WHERE ...]
          ```
    - Query expressions
      - Navigation operator (.) in entity to get a field
      - Arithmetic operators
        - *, /, +, -
      - Comparison operators
        - =, <>, <, <=, >, >=, IS [NOT] NULL, [NOT] BETWEEN
      - Collection operators: [NOT] IN, IS [NOT] EMPTY, [NOT] MEMBER [OF]
      - String operators: [NOT] LIKE
      - Logical operators: AND, OR, and NOT
    - [Pagination with JPQL example](https://github.com/muhamed-hassan/orm-using-jpa/wiki/Pagination-with-JPQL-example)

* Lesson 4
  - Data READ
    - Querying data via JPQL
      - Selecting the entire entity
        - Selecting single record:
          - ```
            String jpqlQuery = "SELECT entity " +
                               "FROM   Entity entity " +
                               "WHERE  entity.id = :idParam [AND entity.field_1 = :param1 ...]"
            EntityType result = entityManager.createQuery(jpqlQuery, EntityType.class)
                                             .setParameter("idParam", idValue)
				             .setParameter("param1", param1_Value)
                                             ...
                                             .setParameter("paramN", paramN_Value)
				             .getSingleResult();
            ```
        - Selecting multiple records with pagination:
          - ```      
            String jpqlQuery = "SELECT entity " +
                               "FROM   Entity entity " +
                               "WHERE  entity.field_1 = :param1 ...";
            List<EntityType> result = entityManager.createQuery(jpqlQuery, EntityType.class)
				                   .setParameter("param1", param1_Value)
                                                   ...
                                                   .setParameter("paramN", paramN_Value)
                                                   .setFirstResult(pageIndex)
				                   .setMaxResults(pageSize)
				                   .getResultList();            
            ```
      - Selecting certain fields of an entity
        - Selecting single record:
          - ```
            String jpqlQuery = "SELECT entity.field_1 [, entity.field_2 ...] " +
                               "FROM   Entity entity " +
                               "WHERE  entity.id = :idParam [AND entity.field_1 = :param1 ...]"
            Object[] result = entityManager.createQuery(jpqlQuery, Object[].class)
                                           .setParameter("idParam", idValue)
				           .setParameter("param1", param1_Value)
                                           ...
                                           .setParameter("paramN", paramN_Value)
				           .getSingleResult();
            ```
        - Selecting multiple records with pagination:
          - ```
            String jpqlQuery = "SELECT entity.field_1 [, entity.field_2 ...] " +
                               "FROM   Entity entity " +
                               "WHERE  entity.field_1 = :param1 ...";
            List<Object[]> result = entityManager.createQuery(jpqlQuery, Object[].class)
				                 .setParameter("param1", param1_Value)
                                                 ...
                                                 .setParameter("paramN", paramN_Value)
                                                 .setFirstResult(pageIndex)
				                 .setMaxResults(pageSize)
				                 .getResultList();
            ```

* Lesson 5
  - Data WRITE
    - [What is a DB transaction?](https://en.wikipedia.org/wiki/Database_transaction)
    - Write operations:
      - Persisting data 
        - ```
          entityManager.persist(newEntity); // id is not created yet
          ```
      - UPDATE
        - ```
          String jpqlUpdate = "UPDATE Entity entity " +
                              "SET    entity.field_1 = :param1 ... " +
                              "WHERE  entity.field_1 = :param1 ...";
          entityManager.createQuery(jpqlUpdate)
                       .setParameter("param1", param1_Value)
                       ...
                       .setParameter("paramN", paramN_Value)
	               .executeUpdate();
          ```
      - DELETE
        - ```
          String jpqlDelete = "DELETE FROM Entity entity " +
                              "WHERE  entity.field_1 = :param1 ... ";
          entityManager.createQuery(jpqlDelete)
                       .setParameter("param1", param1_Value)
                       ...
                       .setParameter("paramN", paramN_Value)
	               .executeUpdate();
          ```

* Lesson 6
  - Application configuration:
    - Java EE framework environment
      - Configuring [persistence.xml](https://github.com/muhamed-hassan/orm-using-jpa/wiki/persistence.xml-example) to be able to inject the [EntityManager](https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html) later via [@PersistenceContext](https://docs.oracle.com/javaee/7/api/javax/persistence/PersistenceContext.html)
    - Spring framework environment
      - Configuring [applicationContext.xml](https://docs.spring.io/spring-framework/docs/4.2.x/spring-framework-reference/html/xsd-configuration.html) to be able to inject the [EntityManager](https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html) later via @Autowired
      - Spring Boot environment
        - Configuring [application.properties](https://github.com/muhamed-hassan/orm-using-jpa/wiki/application.properties-example) to be able to inject the [EntityManager](https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html) later via @Autowired