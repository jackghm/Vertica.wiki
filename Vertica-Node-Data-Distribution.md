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
