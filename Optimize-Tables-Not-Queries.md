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