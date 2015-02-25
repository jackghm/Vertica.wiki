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

# Table definition

Let's jump right in with a contrived Aggregate table definition. We will then break down the how/why we defined the table the way we did (or you could read from the bottom up :-) )
This contrived table is used by the Analytics team to do ad-hoc queries, as well as dashboards showing "user event" counts by client and country over time.

`vsql> create schema if not exists test;

vsql>

CREATE TABLE test.agg_event_by_client_geo_day
(

 date_id int NOT NULL, -- Format is YYYYMMDD

 client_id int NOT NULL,

 country_id varchar(2) NOT NULL DEFAULT '-',

 uu_day int NOT NULL DEFAULT 0, -- unique user count by day

 event_cnt_day int NOT NULL DEFAULT 0, -- event count by day

 uu_ptd int NOT NULL DEFAULT 0, -- unique user count past thirty days

 event_cnt_ptd int NOT NULL DEFAULT 0, -- event count past thirty days

 created_at timestamp NOT NULL DEFAULT now(), -- when this aggregate record was created

 batch_id int NOT NULL -- a batch identifier from the ETL/Aggregation job process
)

PARTITION BY (date_id); 
-- Note that we can only retain ~2.5 years of daily agg data due to the 1024 ROS Container limit. Don't even get me started on merging ROS containers. It does NOT work <-- Vertica please fix this!!!

ALTER TABLE test.agg_event_by_client_geo_day ADD CONSTRAINT PK_agg_event_by_client_geo_day PRIMARY KEY (date_id, client_id, country_id);

CREATE PROJECTION test.agg_event_by_client_geo_day_p1
(
 date_id ENCODING RLE
, client_id ENCODING RLE 
, country_id ENCODING RLE
, uu_day 
, event_cnt_day 
, uu_ptd 
, event_cnt_ptd 
, created_at
, batch_id ENCODING RLE)

AS
SELECT 
 date_id
, client_id 
, country_id
, uu_day 
, event_cnt_day 
, uu_ptd 
, event_cnt_ptd 
, created_at
, batch_id

FROM test.agg_event_by_client_geo_day

ORDER BY client_id, date_id, country_id, batch_id

SEGMENTED BY hash(date_id, client_id, country_id) ALL NODES KSAFE 1;

-- Note: Vertica will implicitly create a buddy projection offset by 1, when the first row is inserted into this table

-- Note: for Dimension tables the super PROJECTION will likely be UNSEGMENTED ALL NODES since all of the physical data is on every node and there is no need for a hash(key)`

# PROJECTION
"**What**" data is stored
* The Vertica physical table definition and the *column* storage is managed through Projections. 
Every Vertica table needs one projection (a Super Projection) which is defined with every column in the table

# SEGMENTED

"**Where**" data is stored
* Data is distributed across cluster nodes by segmenting data using a hash key
* The goal of segmenting tables is to distribute data evenly across database nodes in the cluster, so that all nodes can participate in query execution
* Since the Primary key (or Unique Constraint) uniquely identifies every row in a table, these columns make a good hash key. Until they don't (smile) More on that in a future best practices Wiki.

# PARTITION
"**How**" data is stored
* Partitioning specifies how data is organized on individual nodes
* Partitioning attempts to introduce hot spots within the node, providing a convenient way to quickly drop data (e.g., DROP PARTITION) and reclaim disk space
* Partitioning also improves query performance by enabling predicate pruning and parallelism across the cluster
* In our example, the `date_id` makes a good PARTITION column for a number of reasons;
** Dropping a partition is a very fast operation in Vertica (vs. DELETE), so if we need to rerun a job we can simply drop a day(s) partition and then re-import (INSERT) those day(s) records. 
**This is also a good model for idempotent jobs. A good rule of thumb is to partition on a column value that matches the *batch of records* you import with your job (e.g., Inserting data by day)
Note: Vertica has an upper bound of 1024 partitions (1,024 days in our example). 

# Primary Key (PK)
In order to support fast bulk loading into your tables, Vertica, unlike MySQL or other RDBMS, does *not* enforce Unique key constraints on INSERT. 

So why have a PK on every Vertica table?
The Primary Key definition allows you to run ANALYZE_CONSTRAINTS() to find duplicate key violations. Without a PK you can't identify and remove duplicate rows in your table.
The PK also gives the optimizer better information for producing query execution plans and the PK is also likely the best Hash key to use for SEGMENTING your data 
Note: You typically find duplicate rows in Vertica when a join fails

# ORDER BY And Cardinality

"**How**" data is ordered

In Vertica, the columns in your ORDER BY clause are used to help optimize query performance. The ORDER BY shares some behaviors similar to a MySQL Key/Index
The sort order optimizes for a specific query or commonalities in a class of queries based on the query predicate
The ORDER BY clause specifies a projection's sort order, which localizes logically grouped values so that a disk READ, can pick up many results at once
The best sort orders are determined by query WHERE clauses (predicates)

For example, if a projection's sort order is (x, y), and the query's WHERE clause specifies (x=1 AND y=2), all of the needed data is found together in the sort order, so the query runs almost instantaneously

In general, if you don't filter or group by a column, you don't need it in the ORDER BY clause. So in our example you'll note that we did not include a few columns. That said, we will discuss why you might include a column anyway.
If you do not specify a sort order, HP-Vertica uses the order in which columns are specified in the column definition as the projection's sort order. I always prefer to be explicit in definitions in the event the implicit behavior changes.

Low cardinality columns used in predicates, should be ordered first, in your ORDER BY column list. 

This is a VERY IMPORTANT part of optimizing your table/queries