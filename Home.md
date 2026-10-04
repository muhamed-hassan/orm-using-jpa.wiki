![136acde59b8ec0fc271f534e3f5a6494](https://github.com/user-attachments/assets/3f4cf468-5d08-4bf2-98d9-a4f993cc8050)

***

# References:

* [Understanding JPA 2.2 Java Persistence API](https://github.com/user-attachments/files/24014568/Understanding_JPA_2_2_Java_Persistence_API.pdf)

* [JPA 2.0](https://github.com/user-attachments/files/23625944/JPA.2.0.pdf)

* [ObjectDB](https://www.objectdb.com)

* [Pro JPA 2 in Java EE 8, 3rd Edition](https://github.com/user-attachments/files/18755060/Keith.M.Schincariol.M.Nardone.M.-.Pro.JPA.2.in.Java.EE.8.3rd.Edition.-.2018.pdf)

* [High Performance Java Persistence](https://github.com/user-attachments/files/18813912/High-Performance.Java.Persistence.pdf)

* [Mastering the Java™ Persistence API](https://github.com/user-attachments/files/18813918/Mastering-the-Java.-Persistence-API.pdf)

* [Spring Data JPA](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)

* [Java Persistence API](https://en.wikibooks.org/wiki/Java_Persistence/Print_version)

***

Start on tutorials from [**here**](https://github.com/muhamed-hassan/orm-using-jpa/wiki/Learning-Plan).

Paper 📃 and pen 🖊 mates 😇 before moving on to apply on real world application.

![giphy-1](https://github.com/user-attachments/assets/04a3a958-a031-4e2d-b88d-08664f8d3660)

***

# Objective:

Is to qualify yourself using paper and pen as much as you can before start applying those stuff on [spring-boot](https://en.wikipedia.org/wiki/Spring_Framework#Spring_Boot) applications based.

![129191080-723b3b46-4e0b-4aa5-8eb9-Spring Boot](https://github.com/user-attachments/assets/64d56903-9662-4cb8-99a6-605cb69fc555)

***

* MySQL driver library.
  - ```
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
    </dependency>
    ```

* You do not have to include any ORM library when working with Java EE framework, because JPA is already included.

* If you're working with spring-framework, you have the below 2 options:
  - old way
    - ```
      <dependency>
          <groupId>org.springframework.data</groupId>
          <artifactId>spring-data-jpa</artifactId>
          <version>[USED_SPRING_VERSION]</version>
      </dependency>
      ```
  - new way using spring-boot (just include the below dependency in your pom.xml)
    - ```
      <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-data-jpa</artifactId>
      </dependency>
      ```

***

# Real world example utilizing spring-framework:

This example focuses on the persistence layer of the application.

### persistence layer of [bank_xyz application](https://github.com/muhamed-hassan/bank_xyz):

* [Mapped JPA entities](https://github.com/muhamed-hassan/bank_xyz/tree/master/src/main/java/app/persistence/entities)

* [Repository for each primary entity](https://github.com/muhamed-hassan/bank_xyz/tree/master/src/main/java/app/persistence/repositories)

