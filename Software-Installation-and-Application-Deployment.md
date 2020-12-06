# Server 1 (Database)
## Prerequisites
* All steps in section 2 “Server Configurations” have been performed.
## Installation Steps
1. Open SQL Server Management Studio and log into the server and instance using the account name and password provided in section 2.1.3.
 
2. Create a new database catalog named “MultiVendorDesignStore”. 
 
3. Create a new user configured for SQL Authentication named “role_name”  where role and name is role and name of the assignee, for example “developer_goutham”
   For now we are using the credentials provided in section 3.1.3.
4.	Update the user mapping for the user created in step 8 to add the following database role memberships for the catalog created in step 2:
    * aspnet_Membership_BasicAccess
    * aspnet_Membership_FullAccess
    * aspnet_Membership_ReportingAccess
    * aspnet_Personalization_BasicAccess
    * aspnet_Personalization_FullAccess
    * aspnet_Personalization_ReportingAccess
    * aspnet_Profile_BasicAccess
    * aspnet_Profile_FullAccess
    * aspnet_Profile_ReportingAccess
    * aspnet_Roles_BasicAccess
    * aspnet_Roles_FullAccess
    * aspnet_Roles_ReportingAccess
    * aspnet_WebEvent_FullAccess
    * db_owner
5.	Once the necessary access is provided, owner can perform the tasks he is assign to using the database.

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

5.	Right Click on the Project File and select Publish to Elastic Beanstalk 
6.	Select Create a new environment and click Next
        Once published, if you need to deploy the changes then click on Redeploy on same environment.
7.	Provide the name of Application Environment and check availability. As we were testing it in the prod we named it OneStopShop-prod.
        Click Next.
8.	Choose the following configurations:
                Container Type: 64bit Windows Server Core v2.6.0 running IIS 10.0
        	Security Groups: Created while setting up the account[see REF-3]
        Click Next.
9.	Select role as shown below
        Click Next.
10.	Build and Deploy settings
              a.	Project Build Configurations: During Product Phase we kept it as Debug| Any CPU but once released we changed it to Release| Any 
                        CPU
              b.	Framework: This will auto-fill from the application type as we have only one option in the drop-down
              c.	App path: We kept it default as the website path
        Click Finish. 
11.	Click Deploy in the next prompt.
12.	You can track progress within the Visual Studio
13.	You can also login to the AWS and go to the Elastic Beanstalk environment where the application is deployed
                   The Grey color in Health shows it is still deploying.
                   Once deployed, the Health changes to green.
                   The URL is the application URL which is also accessible from Visual Studio
 

