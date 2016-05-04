1. Creating tables from class files using hbm2ddl.auto

Hibernate: drop table participant_table_per_hierarchy if exists
Hibernate: drop sequence if exists hibernate_sequence
Hibernate: create sequence hibernate_sequence start with 1 increment by 1
Hibernate: create table participant_table_per_hierarchy (participant_type varchar(31) not null, id integer not null, ins_ts timestamp, date_joining timestamp, date_leaving timestamp, email varchar(255), upd_ts timestamp, name varchar(255), phoneNumber integer, title integer, linked_in_url varchar(255), rates_per_hour double, trainer_type integer, college varchar(255), degree varchar(255), year_passing_out integer, primary key (id))

2. Mapping collection with giving type
Could not determine type for: java.util.Set, at table: trainer_table_per_subclass_criteria, for columns: [org.hibernate.mapping.Column(skills)]
