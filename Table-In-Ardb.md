# Table in Ardb
A Table with a few keys and columns is like a 'table' in relation databases. You can store/retrive data by the commands list below. 

#### TCreate tablename numkeys key [key …]
Create a table named by 'tablename' with keys.
##### Examples
	tcreate mytable domain url 

#### TLen tablename
Returns the row size (number of elements) of the table stored at tablename.
##### Examples
	Tlen mytable 

#### TDesc tablename
Returns the key/column description of the table stored at tablename.
##### Examples
	Tdesc mytable 

#### TInsert tablename numkvs key value [key value …]  
or more SQL like:
#### TInsert tablename key=value[,key=value …] 
Insert keys and column values into a table.
##### Examples
<<<<<<< HEAD
	tinsert mytable 4 dm www.google.com url page1 pv 10 uv 2
	tinsert mytable dm=www.google.com,url=page1,pv=10,uv=2  
=======
	tinsert mytable 4 domain www.google.com url page1 pv 10 uv 2 
>>>>>>> d20a0689790c71ea870e4fb3efcc88e5f9150bc3
 
#### TReplace tablename numkvs key value [key value …]
or more SQL like:
#### TReplace tablename key=value[,key=value …] 
Replace keys and column values into a table.
##### Examples
<<<<<<< HEAD
	treplace mytable 4 dm www.google.com url page1 pv 10 uv 3
	treplace mytable dm=www.google.com,url=page1,pv=10,uv=3  
=======
	treplace mytable 4 domain www.google.com url page1 pv 10 uv 2  
>>>>>>> d20a0689790c71ea870e4fb3efcc88e5f9150bc3
	
#### TUpdate tablename numkvs key value [key value …] where condition [[and|or] condtion ...]
or more SQL like:
#### TUpdate tablename key=value[,key=value …] where condition [[and|or] condtion ...] 
Update a table with conditions. 'condition' is a compare expression.
##### Condition
Condition := KEY CMP_OPERATOR VALUE

Note: Only key defined in 'TCreate' can be used as KEY.

Only 6 compare operators(=|<=|>=|!=|>|<) supported 

	domain=www.google.com
	domian<=www.google.com
	domain>=www.google.com
	domain<www.google.com
	domain>www.google.com
	domain!=www.google.com
##### Examples
<<<<<<< HEAD
	tupdate mytable 1 pv 2 where url=page4 and dm=www.google.com
	tupdate mytable pv=2,uv=1 where url=page4 and dm=www.google.com
=======
	tupdate mytable 1 pv 2 where url=page4 and domain=www.google.com
>>>>>>> d20a0689790c71ea870e4fb3efcc88e5f9150bc3
	
  
#### TDel tablename [where condition [[and|or] condtion …]]
Delete from a table with conditions. 'condition' is a compare expression.

##### Examples
	tdel mytable  //clear a table
	tdel mytable where url=page2
	
#### TGetAll tablename
Retrive all key and column values from a table.

##### Examples
	tgetall mytable  
	
<<<<<<< HEAD
#### TGet tablename numnames name [name …] [ORDERBY pattern] [LIMIT offset count] [ASC|DESC] [ALPHA] [AGGREGATE SUM|MIN|MAX|COUNT|AVG] [WHERE condition [[AND|OR] condtion …]]
or more SQL like:
#### TGet tablename name[,name …] [ORDERBY pattern] [LIMIT offset count] [ASC|DESC] [ALPHA] [AGGREGATE SUM|MIN|MAX|COUNT|AVG] [WHERE condition [[AND|OR] condtion …]] 
=======
#### TGet tablename numnames name [name …] [ORDERBY pattern] [LIMIT offset count] [ASC|DESC] [ALPHA] [AGGREGATE SUM|MIN|MAX|COUNT|AVG] [WHERE condition [AND|OR condtion …]]
>>>>>>> d20a0689790c71ea870e4fb3efcc88e5f9150bc3
Return key/column values from a table.

##### Examples
	tget mytable 1 pv aggregate sum where domain=www.google.com
	tget mytable 2 domain pv where domain=www.google.com and url=page1
	tget mytable domain,pv where domain=www.google.com and url=page1

	
#### TCreateIndex tablename colname
Create table index for common column(not keys). It would improve 'tget/tupdate' performance for where conditions specified on the column. 

##### Examples
	tcreateindex mytable pv
	//'tget' performance would be improved after 'tcreateindex'
	tget mytable 1 pv where pv=10    
	
