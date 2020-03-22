# Back End Team Task #256: Change the image type in database & populate the DB with machine images 
Task: https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/issues/256

There was an issue trying to change the ModelPhoto datatype from image to varchar so I had to delete the column completely and add it back to the table. From there I added the images to the column. 

Queries to drop and add ModelPhoto column:

`alter table [dbo].[Machines] drop column ModelPhoto`

`alter table [dbo].[Machines] add column ModelPhoto varchar(500)`

Query to add URL images to ModelPhoto column:

`update [dbo].[Machines]`
`set ModelPhoto = '(URL goes here)'`
`where MachineID = (machineID number goes here)`

Requirements: Azure Subscription, Azure Server, Azure Database, access to Azure Server and Database

Step 1: Login into Azure portal 

Step 2: Go to **All Resources**

Step 3: Scroll all the way to the bottom and click on the database resource `yoz-sql-feat-usw2-task2 (yoz-sql-server-task2/yoz-sql-feat-usw2-task2)`

Step 4: On left hand side click on **Query Editor (preview)**

Step 5: Enter password SQL server authentication 

Step 6: In the SQL query box use `select * from [dbo].[Machines]`

Step 7: Click the **Run** button and scroll right and you will see image URLs in the ModelPhoto column