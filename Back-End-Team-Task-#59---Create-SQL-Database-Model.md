# Create SQL Database Model
Task: [Task #59: Create SQL Database Model]( https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/issues/59)

Prerequisites: Azure SQL Database, Azure SQL Server, Visual Studio 2019, permissions to `yoz-sql-feat-usw2-task2 (yoz-sql-server-task2/yoz-sql-feat-usw2-task2)` database and `yoz-sql-server-task2` server, and server log in information

Step 1: Connect server to Visual Studio 
* Open Visual Studio
* Select **View** then **SQL Server Object Explorer**
* Click on the **SQL Server icon**
* Click on **Azure** in the **Connect** box
* Fill in the fields with the server name, server username, and server password

Step 2: Click on **yoz-sql-feat-usw2-task2.database.windows.net**

Step 3: Click on **Databases**

Step 4: Click on **yoz-sql-feat-usw2-task2**

Step 5: Right click on **Tables** and click **Add New Table**

Step 6: In the queries box add this query (or pull query from **feature-kiara-task59** branch in GitHub):
 
`CREATE TABLE Vendors (`
`VendorID int not null IDENTITY(1,1),`
`Vendor varchar(255) not null,`
`PRIMARY KEY(VendorID)`
`);`


`CREATE TABLE Locations (`
`LocationID int NOT NULL IDENTITY(1,1),`
`LocationName varchar(255) not null,`
`StreetAddress varchar(255) not null,`
`City varchar(255) not null,`
`State varchar(2) not null,`
`ZipCode varchar(15) not null,`
`PhoneNum varchar(25) not null,`
`PRIMARY KEY (LocationID)`
`);`

`CREATE TABLES Machines(`
`MachineID int not null identity(1,1) primary key,`
`Model varchar(255) not null,`
`ModelNum varchar(255) not null,`
`ModelPhoto image null,`
`SerialNum varchar(255) not null,`
`VendorID int not null FOREIGN KEY REFERENCES Vendors(VendorID),`
`LocationID int not null FOREIGN KEY REFERENCES Locations(LocationID)`
`);`

(Note: if there are error warnings create the tables one by one)

Step 7: Click the **Update** button and wait then click **Update Database**

Step 8: Click the **Refresh** button to see the newly created tables 

