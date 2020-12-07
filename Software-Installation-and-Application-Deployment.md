# Server 1 (Database)
## Prerequisites
* All steps in section 2 “Server Configurations” have been performed.
## Installation Steps
Below are the steps in order to deploy the database into your database platform.
1.	Open the  provided Code in Visual Studio 2019
2.	Add the database connection to the project. 
3.	Update the Connection String in appsettings.json with your database connection information.
You can do one of the following to add tables to your database.
### Run the migration in the Visual Studio Project
a.	Open Package Manager Console
b.	Type “Add-Migration Initial”
c.	Once migration succeed, update the database by typing “Update-Database”
d.	Refresh the Database Connection and you would be able to see the MultiVendorDesignStore table in the Database.

### Execute the provided script
Create Script for MultiVendorDesignStore tables is in the next page. You can also create the database and execute the following script which will create all the required tables. 




## Configured Values
Use the information below to make note of the values for your installation environment for future reference. 

* Initial application administrator domain account name - database-1.ctihojjp9yvl.ca-central-1.rds.amazonaws.com\admin
* UserId - admin
* Account password - Contact System Administrator for Password



# Server 2 (Web Application).
## Prerequisites
1.	All steps in section 2 “Server Configurations” have been performed.
2.	All steps in section 3.1 “Software Installation, Server 1 (Database)” have been performed.

## Installation Steps
1.	Contact your Agile Customer and ask to add for the following:
                         
                  a.	Provide AWS Key and Secret Key to connect it through Visual Studio
2.	Open Visual Studio 
3.	Login to AWS Explorer using key and secret key
4.	Open appsettings.json and add the following
              
                  a.	Connection Strings:
                        	Data Source: [ [Server name] from section 2.1.3]
                          	Password: [[account password] from section 3.1.3]
                                Initial Catalog:[ [Catalog name] from 2.1.3]
 
                  b.	Stripe
                        	Secret Key: [[Stripe Secret Key] from section 2.2.2]
                         	Publishable Key: [[Stripe Publishable Key] from section 2.2.2]

5.	Right Click on the Project File and select Publish. This will deploy the application on Microsoft Azure Environment
6.	It will prompt you to login using your Microsoft Azure credentials you provided while creating the account. (REF-3)
7.	Create a new environment and click Next
        Once published, if you need to deploy the changes then click on Redeploy on same environment.
8.	Provide the name of Application Environment and check availability. We named it OneStopShop
        Click Next.
        Click Finish.
9.	Click Deploy in the next prompt.
10.	You can track progress within the Visual Studio
 

The URL is the application URL which is also accessible from Visual Studio


