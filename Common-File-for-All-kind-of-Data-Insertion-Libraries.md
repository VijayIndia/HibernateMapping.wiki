1. Creating a Common Package for Different kinds of DataStorage mechanisms.

**Step 1:**
            Declare jdbc Connection in a properties file.

            jdbc.url//Contains IpAddress:port/DatabaseName

            jdbc.userName//Provides the UserName to access that Database

            jdbc.Password//Provides the Password to access that Database

            jdbc.DriverName//Provides the Driver which is gonna be used in the project

**Step 2:** (https://stackoverflow.com/questions/7405052/how-to-load-data-from-property-file-into-bean-property-values)

       Load the Properties file through Spring bean(beans.xml) and inject it into SqlAccess Class(DataAccess Object (According to DAO Pattern).

**Step 3:** (https://javarevisited.blogspot.com/2012/06/jdbc-database-connection-pool-in-spring.html#axzz65yQcetlr)
