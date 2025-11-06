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
  - [What is Java persistence ?](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#What_is_Java_persistence?)

* Lesson 2
  - [Mapping](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Mapping) -> ([Annotation](https://en.wikibooks.org/wiki/Java_Programming/Annotations) based mapping is **preferred** because of its simplicity)
    - [Tables](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Tables)
      - [Basic Attributes](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Basics)
        - Nice to re-check [data types](https://en.wikipedia.org/wiki/Data_type) in computer science
      - [Identity, Primary Keys and Sequencing](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Identity)
      - [Inheritance](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Inheritance)
      - [Embeddables (Aggregates, Composite or Component Objects)](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Embeddables)
    - [Relationships](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Relationships) -> (Unidirectional association usage is **preferred** because of its low overhead and it covers most of use cases based on your design. DO NOT FUCKEN [OVER-ENGINEER](https://en.wikipedia.org/wiki/Overengineering) anything, follow [KISS](https://en.wikipedia.org/wiki/KISS_principle) as much as you can)
      - [OneToOne](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#OneToOne)
      - [ManyToOne](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#ManyToOne)
      - [OneToMany](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#OneToMany)
      - [ManyToMany](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#ManyToMany)

* Lesson 3
  - Data READ
    - [Querying](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Querying)
    - [JPQL](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#JPQL_BNF)

* Lesson 4
  - Data WRITE
    - [Persisting (insert, update, delete)](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Persisting)
    - [Transactions](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Transactions)
    - [Locking](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Locking)
      - [Optimistic Concurrency Control **is preferred**](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)

