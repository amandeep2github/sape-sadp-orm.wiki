Session for SADP at Sapient.

ORM - Object Relational Mapping.

Most the application require their data to be persisted presenting challenge for developer to learn SQL in addition to computing language in which business logic is written. In addition SQL can vary from one database to another e.g. Oracle DB SQL syntax vary from that of MySQL in some cases. So if database changes developer may have to write new SQL suiting the new database.

The hibernate version used is:
http://hibernate.org/orm/documentation/5.1/

Helpful if have some knowledge of SQL and data modelling. Useful links
http://docs.jboss.org/hibernate/orm/5.1/quickstart/html_single/#preface

The code example uses H2 file based DB. The jar file is in lib folder. Connection parameters are in src/main/resources/hibernate.properties


use jar file to connect to database as
java -jar h2-1.4.191.jar 
this will open browser based H2 Console which can be used for connecting and browsing the db.

Use following values:
Saved Settings: Generic H2 Server

Setting Name: Generic H2 Server

Driver Class: org.h2.Driver  
JDBC URL: jdbc:h2:tcp://localhost/~/CodeConcepts/hibernate/sape-sadp-orm/db/h2db  
User Name: user  
Password: pwd  

e.g. on Window if the h2db is on path: D:\CodeConcepts\sapient\git\sape-sadp-orm\db
then the jdbc url will be:
jdbc:h2:tcp://localhost/D:/CodeConcepts/sapient/git/sape-sadp-orm/db/h2db

A short but good reference mapping inheritance to relational database using hibernate
http://www.javatpoint.com/hibernate-inheritance-mapping-tutorial

For Criteria examples
http://www.tutorialspoint.com/hibernate/hibernate_criteria_queries.htm