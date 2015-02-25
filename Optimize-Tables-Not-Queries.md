**The following Wiki will help you with understanding how Vertica tables are defined, but more importantly how to define Vertica tables that are optimized for disk storage, query performance, and data removal.**

In the event you find this information after you have a number of large tables that need optimizing, I will post another Wiki or Gist on how I go about moving a large table (Billions of rows) to an optimized table.

This post comes from years of experience with analyzing queries and doing a *lot* of table def tuning for storage (RLE) and query predicate perf tuning using partitions and projections. I came upon this method while I was the manager of the Analytics Data Warehouse team at Twitter where we had a pretty big Vertica cluster :-)

** How I came upon this model**
I used a method of selecting a breadth of query_request from users, tools, and jobs that did COPY, INSERT, SELECT, and DELETE on very large tables. 
I used a "scientific" method of running several iterations of DML against the unoptimized baseline table and then against several optimized tables.
Yes, I have used the Database Designer but I find the following method to be more comprehensive and precise. Of course, with both methods there are always questions you should ask yourself. Like, even though this column is not an RLE candidate, should I include this column in the Order By so it is sorted since it is used in joins.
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