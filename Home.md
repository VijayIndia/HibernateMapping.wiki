                                            Hibernate Connection


Step 1:Establish Database connection using **DatabaseConnectionPooling(DBCP)**.

Step 2:



**Database Connection Pooling(DBCP):**

Step 1:Use Apache Commons DBCP 

Step 2:Pass the properties to create DataSource Object(driverClassName,url,username,password)

Step 3:Along with the above properties ,also pass 'validationQuery' to datasource.(It checks DB connection exsist before returning it)[Validation Query Usage](https://stackoverflow.com/questions/15393954/what-is-a-validationquery-with-respect-to-databases-and-jndi)
