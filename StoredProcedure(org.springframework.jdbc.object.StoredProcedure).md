StoredProcedure Library (https://www.tutorialspoint.com/springjdbc/springjdbc_storedprocedure.htm)


Special Cases:

Case 1.Storing Date in Database(By Passing date in String Format from Java, and also receiving as Varchar in storedProcedure)

Case 2.Storing Date in Database(By Passing date in Date & Time format from Java and also receiving as Date in storedProcedure)

Case 3.Storing Date & Time in Database(By Passing Date&Time in Date format from Java and also receiving as DateTime in storedProcedure)


Case 1:

Java Side:

        Date date = new Date();
        DateFormat dateFormat = new SimpleDateFormat("yyyy/MM/dd HH:mm:ss");
        String dateTextFormat = dateFormat.format(date);
        declareParameter(new SqlParameter(PARAM_MOD_DATE_IN_FORMAT,Types.VARCHAR));

Stored Procedure side:

        @modDateInFormat varchar(100)
Case 2:

Java Side:

            Date dNow = new Date();
            declareParameter(new SqlParameter(PARAM_MOD_DATE,Types.DATE));


Stored Procedure side:

             @modDate DateTime2,

Case 3:

        try {
            SimpleDateFormat formatter = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
            String dateInString = "2013-07-05 12:12:12";
            Date date = formatter.parse(dateInString);
        }catch(Exception e){
            Date date=new Date();
        }

        declareParameter(new SqlParameter(PARAM_MOD_DATE_TIMESTAMP,Types.TIMESTAMP));

Stored Procedure side:

       @modDateInTimeStamp DateTime2