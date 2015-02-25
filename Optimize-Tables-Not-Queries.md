**The following Wiki will help you with understanding how Vertica tables are defined, but more importantly how to define Vertica tables that are optimized for disk storage, query performance, and deletes.**

In the event you find this information helpful, but you have a number of large tables that need optimizing, I will post another Wiki or Gist on how I go about moving large tables (Billions of rows) into optimized table defs.

**How I came upon this method**

I came upon this method while I was the manager of the Analytics Data Warehouse team at Twitter where we had a pretty big Vertica cluster :-) 
I chose a breadth of query_request queries from users, tools, and jobs that did SELECT, COPY, INSERT, and DELETE on very large tables. Using a "scientific" method of running several iterations of the queries against the unoptimized table as a baseline, I then ran the same queries against several optimized tables defs.
I have used the Database Designer but I find the following method to be more comprehensive and precise. Of course, with both methods there are always questions you should ask yourself. For instance, even though a column is not an RLE candidate, should I include it in the `Order By` so it will be sorted since it is used in joins.
# Conventions
For HP-Vertica commands using the Command Line Interface (CLI) identifier 

vsql> 

SQL
* a double dash "--" starts a single line comment
* /* a SQL comment block */
* [optional]

Let's start with creating a simple table that we will use later

-- create a test schema so we do not pollute our production schemas

`vsql> create schema if not exists test;`

`vsql> create table test.tmp_column_cardinality (`

`table_name varchar(255) NOT NULL DEFAULT 'Unknown',`

`column_name varchar(255) NOT NULL DEFAULT 'Unknown',`

`column_cardinality_count INT NOT NULL DEFAULT 0,`

`created_at timestamp NOT NULL DEFAULT now() );`

`-- show the table definition`

 `vsql> select export_objects('','test.tmp_column_cardinality'); `