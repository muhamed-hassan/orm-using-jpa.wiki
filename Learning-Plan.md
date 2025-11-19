![54810-nature-mountain-lake-Moraine_Lake-Canada](https://github.com/user-attachments/assets/86fabb46-d6ab-456b-823f-5332e6f2172d)

For short, **Hibernate** is the `ONLY` reference implementation of ORM specs to Java applications which has set JPA as a standard interface of ORM but without implementation via [**Sun Microsystems**](https://en.wikipedia.org/wiki/Sun_Microsystems). So do not bother yourself 😇 with this missy bull shit 💩, because you'll get distracted from a [ton of hell fake 👽 👾 🤖 🤡 😈 😼 🔥 reference implementations](https://github.com/muhamed-hassan/orm-using-jpa/wiki/Fake-JPA-reference-implementations). 

**Reference implementation:** can be interpreted as a concrete function which forced to implement an abstract function via a certain contract.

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
  - Mapping DB tables into java classes that are called entities -> ([Annotation](https://en.wikibooks.org/wiki/Java_Programming/Annotations) based mapping is **preferred** because of its simplicity)
    - [Table](https://en.wikipedia.org/wiki/Table_(database))
      - [Primary key](https://en.wikipedia.org/wiki/Primary_key)
      - Basic attributes
        - Nice to re-check [data types](https://en.wikipedia.org/wiki/Data_type) in computer science
      - Embeddables 
    - [Relationship](https://en.wikipedia.org/wiki/Relation_(database)) -> (Unidirectional association usage is **preferred** because of its low overhead and it covers most of use cases based on your design. DO NOT FUCKEN [OVER-ENGINEER](https://en.wikipedia.org/wiki/Overengineering) anything, follow [KISS](https://en.wikipedia.org/wiki/KISS_principle) as much as you can)
      - [Foreign key](https://en.wikipedia.org/wiki/Foreign_key)
      - Association types
        - @OneToOne
        - @ManyToOne
        - @OneToMany
        - @ManyToMany

* Lesson 3
  - Data READ
    - Querying data via [JPQL](https://en.wikipedia.org/wiki/Jakarta_Persistence_Query_Language)

* Lesson 4
  - Data WRITE
    - Persisting data via (insert, update, delete)
      - What is the persistence context?
        - What is a managed entity?
    - [What is a DB transaction?](https://en.wikipedia.org/wiki/Database_transaction)
      - [Locking](https://en.wikipedia.org/wiki/Record_locking)
        - [Optimistic Concurrency Control **is preferred**](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)

