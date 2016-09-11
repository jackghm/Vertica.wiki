# Understanding Vertica Node Data Distribution

I recently taught "HPE Vertica Resource Management" and
"HPE Vertica Managing a Cluster" classes at the HPE Big Data Conference (BDC) 2016
and I promised to share some code that I demoed, so here you go :-)

-- create a schema for our tests and a place to write our UDFs

`create schema jackg;`

`select node_name, node_address, node_state from nodes;`

> node_name        node_address     node_state  
> ---------------  ---------------  ----------  
> v_pstl_node0001  192.168.220.130  UP          
> v_pstl_node0002  192.168.220.131  UP          
> v_pstl_node0003  192.168.220.132  UP

-- Let's create a table so we can insert some rows to determine which nodes the hash() affinitizes too

-- drop table jackg.testHashNodes cascade;

`CREATE TABLE jackg.testHashNodes
( userId    IDENTITY(1, 1)
, userName  varchar(128) not null default '' );`

`CREATE PROJECTION jackg.testHashNodes_p1
( userId, userName)
as 
  select userId, userName
  from  jackg.testHashNodes
  segmented by hash(userId) ALL NODES ksafe 1;`

`select export_objects('','jackg.testHashNodes');`

/*
THERE IS SO MUCH information in the table def  
README! https://github.com/jackghm/Vertica/wiki/Optimize-Tables-Not-Queries 
*/

`insert into jackg.testHashNodes (userName) values ('');`

`select  node_name, projection_name, row_count
from    projection_storage 
where   projection_name ilike 'testHashNodes%' and anchor_table_schema ilike 'jackg'
and   row_count > 0
order by 1;`

> node_name        projection_name      row_count  
> ---------------  -------------------  ---------  
> v_pstl_node0002  testHashNodes_p1_b0  1          
> v_pstl_node0003  testHashNodes_p1_b1  1  

-- After each insert check the buddy projection (ksafe 1 - offset by one if no fault groups are defined)

-- Insert another record

`insert into jackg.testHashNodes (userName) values ('');`  

-- Now check  projection_storage again

`select  node_name, projection_name, row_count
from    projection_storage 
where   projection_name ilike 'testHashNodes%' and anchor_table_schema ilike 'jackg'
and    row_count > 0
order by 1;`

-- results show we still hash to v_pstl_node0002 projection testHashNodes_p1_b0

> node_name        projection_name      row_count  
> ---------------  -------------------  ---------  
> v_pstl_node0002  testHashNodes_p1_b0  2          
> v_pstl_node0003  testHashNodes_p1_b1  2

`insert into jackg.testHashNodes (userName) values ('');` 
 
-- Now check  projection_storage again

`select  node_name, projection_name, row_count
from    projection_storage 
where   projection_name ilike 'testHashNodes%' and anchor_table_schema ilike 'jackg'
and    row_count > 0
order by 1;`

-- results show we still hash to v_pstl_node0002 projection testHashNodes_p1_b0

> node_name        projection_name      row_count  
> ---------------  -------------------  ---------  
> v_pstl_node0002  testHashNodes_p1_b0  3          
> v_pstl_node0003  testHashNodes_p1_b1  3 

`insert into jackg.testHashNodes (userName) values ('');`  

-- Now check  projection_storage again

`select  node_name, projection_name, row_count
from    projection_storage 
where   projection_name ilike 'testHashNodes%' and anchor_table_schema ilike 'jackg'
and    row_count > 0
order by 1;`

-- results show the 4th record inserted now hashes to v_pstl_node0003  testHashNodes_p1_b0

> node_name        projection_name      row_count  
> ---------------  -------------------  ---------  
> v_pstl_node0001  testHashNodes_p1_b1  1          
> v_pstl_node0002  testHashNodes_p1_b0  3          
> v_pstl_node0003  testHashNodes_p1_b0  1          
> v_pstl_node0003  testHashNodes_p1_b1  3

Also note that we are discovering who our buddy projection nodes are (p1_b1). 

Pretty cool!

I usually use a little bash script that does all this repetitive processing to find out who my buddy node projections map too.
Sometimes I want to know the buddy nodes when I need to do parallel export/imports when migrating very large table projections when a projection refresh in not a viable solution.

Stated differently, we can now see that 

v_pstl_node0002 projection (testHashNodes_p1_b0) has its buddy projection (testHashNodes_p1_b1) on v_pstl_node0003

and now we can see from the row counts that

v_pstl_node0003 projection (testHashNodes_p1_b0) has its buddy projection (testHashNodes_p1_b1) on v_pstl_node0001
which makes sense because the hashing is done in a node ring manner (more on that later)

`insert into jackg.testHashNodes (userName) values ('Jane Doe');` 

-- Now check  projection_storage again

`select  node_name, projection_name, row_count
from    projection_storage 
where   projection_name ilike 'testHashNodes%' and anchor_table_schema ilike 'jackg'
and    row_count > 0
order by 1;`

> node_name        projection_name      row_count  
> ---------------  -------------------  ---------  
> v_pstl_node0001  testHashNodes_p1_b0  1          
> v_pstl_node0001  testHashNodes_p1_b1  1          
> v_pstl_node0002  testHashNodes_p1_b0  3          
> v_pstl_node0002  testHashNodes_p1_b1  1          
> v_pstl_node0003  testHashNodes_p1_b0  1          
> v_pstl_node0003  testHashNodes_p1_b1  3 

-- Now we have written enough rows to see that we are distributing our records accross the entire 3 node cluster

The 5th record we inserted shows

v_pstl_node0001 projection (testHashNodes_p1_b0) has its buddy projection (testHashNodes_p1_b1) on v_pstl_node0002

_note: If you want to easily see Who's Your Buddy? You can truncate the jackg.testHashNodes table in between each check _
_of the projection_storage._ 

For our discussion today I wanted to show you how you can determine what records live on each node (ignoring the buddy projection/node) in order to see if you have a good distribution of data accross all nodes in your cluster.

See the "Why we care" section of this article for more on that.

btw, here are the results from the node dependency table (aka Who's your buddy)

I personally don't find this very usefull (or even accurate only small or large clusters)

`SELECT GET_NODE_DEPENDENCIES('jackg.testHashNodes');`

> GET_NODE_DEPENDENCIES     
                                            
> -------------------------------------------------------------------- 
 
> Deps for table testHashNodes:

> 011 - cnt: 1

> 101 - cnt: 1

> 110 - cnt: 1

` Read the bitmask from right to left

 011 are nodes 1 and 2

 101 are nodes 1 and 3     -- hard to tell who is the buddy unless you *assume* the last node (3) buddy is the first (1)

 110 are nodes 2 and 3 `
