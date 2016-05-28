# Mapping Inheritance in Object Oriented classes to relational database tables.
Relationship between classes in OO language can be of many types and one of that is inheritance. However on database the relation between tables does not have this concept of inheritance. The closest to inheritance is a relationship called 'weak entity' where a table does not has its own primary key.

For this exercise will using following example which showing inheritance of classes in java.

In a training management system, participants can be of two types

![Class diagram Inheritance](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/starUML/tablePerHierarchy.png)

## Table per Hierarchy

Where only one table is made in db to represent this relation

Pros: 
No joins or unions by hibernate while fetching data

Cons: 
if there are lot of properties which are not common then lot of columns corresponding to different properties will have null values as shown in figure below.

![Table with all but some null values](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/table-per-hierarchy.png)

As all the data is in one table only simple select is used to fetch all the participants

select this_.id as id2_0_0_, this_.ins_ts as ins_ts3_0_0_, this_.date_joining as date_joi4_0_0_, this_.date_leaving as date_lea5_0_0_, this_.email as email6_0_0_, this_.upd_ts as upd_ts7_0_0_, this_.name as name8_0_0_, this_.phoneNumber as phoneNum9_0_0_, this_.title as title10_0_0_, this_.linked_in_url as linked_11_0_0_, this_.rates_per_hour as rates_p12_0_0_, this_.trainer_type as trainer13_0_0_, this_.college as college14_0_0_, this_.degree as degree15_0_0_, this_.year_passing_out as year_pa16_0_0_, this_.participant_type as particip1_0_0_ from participant_table_per_hierarchy this_


## Table per Concrete Class

Where for every class a table is made in db to represent this relation

Pros and cons will in this case will opposite of pros and cons of table per hierarchy i.e.

Pros: 
No null values in the tables as each table is specific to only that class.

Cons: 
Duplication of data columns in the tables
hibernate uses unions for fetching data

Tables for such mapping will be following. Highlighted are the columns duplicated in each table.

![Table for parent class](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/table-per-concrete-class-parent.png)

![Table for child class Trainer](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/table-per-concrete-class-1.png)

![Table for child class Trainee](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/table-per-concrete-class-2.png)



e.g. for the above relation for fetching all the participants following query is used:


select this_tab.id as id1_0_0_, this_tab.ins_ts as ins_ts2_0_0_, this_tab.date_joining as date_joi3_0_0_, this_tab.date_leaving as date_lea4_0_0_, this_tab.email as email5_0_0_, this_tab.upd_ts as upd_ts6_0_0_, this_tab.name as name7_0_0_, this_tab.phoneNumber as phoneNum8_0_0_, this_tab.title as title9_0_0_, this_tab.linked_in_url as linked_i1_2_0_, this_tab.rates_per_hour as rates_pe2_2_0_, this_tab.trainer_type as trainer_3_2_0_, this_tab.college as college1_1_0_, this_tab.degree as degree2_1_0_, this_tab.year_passing_out as year_pas3_1_0_, this_tab.clazz_ as clazz_0 from (

select id, ins_ts, date_joining, date_leaving, email, upd_ts, name, phoneNumber, title, null as linked_in_url, null as rates_per_hour, null as trainer_type, null as college, null as degree, null as year_passing_out, 0 as clazz_ from **participant_table_per_concrete_class**

**union all**

select id, ins_ts, date_joining, date_leaving, email, upd_ts, name, phoneNumber, title, linked_in_url, rates_per_hour, trainer_type, null as college, null as degree, null as year_passing_out, 1 as clazz_ from **trainer_table_per_concrete_class**

**union all**

select id, ins_ts, date_joining, date_leaving, email, upd_ts, name, phoneNumber, title, null as linked_in_url, null as rates_per_hour, null as trainer_type, college, degree, year_passing_out, 2 as clazz_ from **trainee_table_per_concrete_class** ) this_tab

## Table per Subclass

Where for every class a table is made in db to represent this relation but its different from table per concrete class in the way that columns are not duplicated in the tables.

Tables for such mapping will be following. Highlighted are the columns used in join clause.

![Table for parent class](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/table-per-subclass-parent.png)

![Table for child class Trainer](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/table-per-subclass-1.png)

![Table for child class Trainee](https://github.com/amandeep2github/sape-sadp-orm/blob/master/docs/table-per-subclass-2.png)

e.g. for the above relation for fetching all the participants following query is used where join clause is used

select this_.id as id1_0_0_, this_.ins_ts as ins_ts2_0_0_, this_.date_joining as date_joi3_0_0_, this_.date_leaving as date_lea4_0_0_, this_.email as email5_0_0_, this_.upd_ts as upd_ts6_0_0_, this_.name as name7_0_0_, this_.phoneNumber as phoneNum8_0_0_, this_.title as title9_0_0_, this_1_.linked_in_url as linked_i1_2_0_, this_1_.rates_per_hour as rates_pe2_2_0_, this_1_.trainer_type as trainer_3_2_0_, this_2_.college as college1_1_0_, this_2_.degree as degree2_1_0_, this_2_.year_passing_out as year_pas3_1_0_, case when this_1_.id is not null then 1 when this_2_.id is not null then 2 when this_.id is not null then 0 end as clazz_0_ from **participant_table_per_subclass this_ 
left outer join trainer_table_per_subclass this_1_ on this_.id=this_1_.id 
left outer join trainee_table_per_subclass this_2_ on this_.id=this_2_.id**

## Using Criteria query
The classes mapped using hibernate can use classes org.hibernate.Criteria and org.hibernate.criterion.* to fetch data from the database with added conditions. Criteria API supports Function chaining pattern which can be used to add Criterions to build complex criteria e.g.

    Criteria criteria = session.createCriteria(Trainer.class);
    Criterion criterion1 = Restrictions.eq("name", "Amit");
    Criterion criterion2 = Restrictions.eq("title", TITLE.SAL1);
    criteria.add(criterion1);
    criteria.add(criterion2);
    criteria.list();
    
    is same as 		
    
    criteria.add(Restrictions.eq("name", "Amit")).add(Restrictions.eq("title", TITLE.SAL1)).list();





