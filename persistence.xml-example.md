```
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.2"
             xmlns="http://xmlns.jcp.org/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
                                 http://xmlns.jcp.org/xml/ns/persistence/persistence_2_2.xsd">

    <persistence-unit name="myPersistenceUnit" transaction-type="JTA">

        <provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>

        <jta-data-source>datasource/datasourceName</jta-data-source>

        <!-- Managed classes (entities) annotated by @Entity -->
        <!-- Enables auto discovery of persistent classes, -->
        <!-- otherwise they must be listed using <class>  -->
        <exclude-unlisted-classes>false</exclude-unlisted-classes>

        <properties>
            <!-- Database connection properties -->
            <property name="javax.persistence.jdbc.driver" value="com.mysql.jdbc.Driver"/>
            <property name="javax.persistence.jdbc.url" value="jdbc:mysql://<DNS_OF_DATABASE_SERVER>/<DATABASE_NAME>"/>
            <property name="javax.persistence.jdbc.user" value="<USERNAME>"/>
            <property name="javax.persistence.jdbc.password" value="<PASSWORD>"/>
        </properties>

    </persistence-unit>

</persistence>
```