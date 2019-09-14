                                            Hibernate Connection


**Step 1:** Establish Database connection using **DatabaseConnectionPooling(DBCP)**.

**Step 2:** Establish Sql Connection using **JTDS** (Readymade driver for Mssql)

**Step 3:** Choose the Framework to use and provide the Datasource Connection (**Hibernate Template**)

**Step 4:** Add the Hibernate core jar to the project as its a Hibernate Project   

**Step 5:** As we are gonna use HibernateTemplate framework,Add the Spring orm framework to the project. 



**Database Connection Pooling(DBCP):**

Step 1:Use Apache Commons DBCP 

Step 2:Pass the properties to create DataSource Object(driverClassName,url,username,password)

Step 3:Along with the above properties ,also pass 'validationQuery' to datasource.(It checks DB connection exsist before returning it)[Validation Query Usage](https://stackoverflow.com/questions/15393954/what-is-a-validationquery-with-respect-to-databases-and-jndi)

**JTDS Driver :**

While providing the dataSource parameters,provide the jtds driver and jtds sql connection url details.

**Passing DataSource connection to Framework:**

Step 1:We choose hibernateTemplate framework as its easy to use the hibernate features using hibernateTemplate.

Step 2:We also have added hibernate core jar and Spring orm jar to the project

Step 3:Pass the following parameters to 'LocalSessionFactoryBean'

             i)DataSource connection to LocalSessionFactoryBean

             ii)Hibernate Properties 

             iii)Hibernate Mapping files 


