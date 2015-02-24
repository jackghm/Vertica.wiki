The following document will help with defining Vertica tables that are optimized for disk storage, query performance, and data removal.
After a couple years of analyzing queries and doing a *lot* of table def tuning for storage (RLE) and query perf using partitions and projections, and having used the Database Designer
# Conventions
For HP-Vertica commands using the Command Line Interface (CLI) identifier 

vsql> 

SQL
* a double dash "--" starts a single line comment
* /* a SQL comment block */
* [optional]

# tl;dr 
To create optimized tables I recommend reading the rest of this Wiki, but if you need a simple test table, here is an example. 

-- create a test schema so we do not pollute our production schemas

`vsql> create schema if not exists test;`

`vsql> create table test.tmp_column_cardinality (`

`table_name varchar(255) NOT NULL DEFAULT 'Unknown',`

`column_name varchar(255) NOT NULL DEFAULT 'Unknown',`

`column_cardinality_count INT NOT NULL DEFAULT 0,`

`created_at timestamp NOT NULL DEFAULT now() );`

`-- show the table definition`

 `vsql> select export_objects('','test.tmp_column_cardinality'); `