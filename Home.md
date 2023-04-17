AF.DataAccessor is a free Sql database connector for Dot net projects, available in nuget or you can download from this site.

## Introduction
There are two different approach to connect sql database. First, ado.net with store procedure and second is ORM, like Entity framework.

Generally, Architects and developers prefer Ado.net for performance over Entity framework. But biggest pain point of Ado.net is, Developers need to write some piece of code for managing connection. improper connection management can lead to connection leakage.

The sql connector AF.DataAccessor can make life easy by taking care of connection management.It also support multiple database connection. 

## Step by step implementation guide
First, create a new project. here, i am creating console application. you can also choose window or web project.

![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataAccessor/Step1.PNG)


Click on Next, it will open up next window. 

![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataAccessor/Step2.PNG)


Click Next, it will open up next window. 


![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataAccessor/Step3.PNG)

Select framework and click on Create. It will create new console application.

![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataAccessor/Step4.PNG)


Now go to Tools->NuGet Package Manage->Package Manager console and type command  install-package AF.DataAccessor. 

![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataAccessor/Step5.PNG)

Nuget package AF.DataAccessor is installed and below configuration (Highlighted lines) added in web.config file. Before install package, ensure `<configSections> </configSections>` is in config file. 


`<configuration>`                                        
`<configSections>`

`<section name="AFServerSection" requirePermission="false"` `type="Architecture.Foundation.DataAccessor.Configuration.Server.AFServerSection, Architecture.Foundation.DataAccessor" />`

`<section name="AFDatabaseSection" requirePermission="false"` `type="Architecture.Foundation.DataAccessor.Configuration.Database.AFDatabaseSection,` `Architecture.Foundation.DataAccessor" />`
    
`</configSections>`

`<AFServerSection>`                                                         
`<Elements>`                                                                  
`<add Order="1" ServerName="localhost" />`                                                  
`</Elements>`                                                             
`</AFServerSection>`                                                                  

`<AFDatabaseSection>`                                                             
`<Elements>`                                                                  
`<add Name="AF" InitialCatalog="Database Name" UserID="userID" Password="password" />`                      
`</Elements>`                                                                           
`</AFDatabaseSection>`                                                                       

`</configuration>`                                                       


Change server name, Initial Catalog, user id and password as per your environment. If you want to use windows authentication to connect sql server, then remove UserID & Password attribute.


`<AFDatabaseSection>`                                                                                                  
`<Elements>`                                                                                            
`<add Name="AF" InitialCatalog="Database Name" />`                                                
`</Elements>`                                                         
`</AFDatabaseSection>`                                                                                            


Now add Data access class in your project and decorate the class with Attribute AFDataStore and pass connection key into the attribute. here, connection key is AF which is default name, added with installation. you may change the connection key in web.config - > AFDatabaseSection.

Inherit class AFDataStoreAccessor  in Data access class. 

![](http://i.imgur.com/QS12RKP.png)

Your application is now ready to connect database. 

Lets, do insert operation using this component. Create web page to accept data from user and then send DTO object to data access class to insert record into table. 

![](http://i.imgur.com/hia6hZB.png)


The framework automatically close database connection after execution of sql command. 

It is very simple. Right ? Lets fetch records from database by creating data reader.

![](http://i.imgur.com/Ntt6srC.png)


After fill data into DTO object, remember to close data reader. Connection needs to keep alive to fetch data. hence the framework keep connection open until data reader is closed.

## Configure multiple Database server

The framework support to configure multiple database server. In case of disaster or for any other reason, the main database server goes down, the framework connect to backup server automatically and when the main database server back to operation, the framework automatically switch back to main server.

The framework takes max 15 minute time for switch operation.

Lets configure the framework with two database server. open Web.config file and update below section.

`<AFServerSection>`                                           
`<Elements>`                                                
`<add Order="1" ServerName="localhost" />`                                          
`<add Order="2" ServerName="server2" />`                                        
`</Elements>`                                     
`</AFServerSection>`                                               


By *Order*, component decides main server and backup server. The server with *Order=1* has highest priority and would be treated as main server. The server with *Order=2* has lower priority and would be considered as backup server. You can change the main & backup server by changing the *Order* no.

With this component, you can configure n number of database server, each with unique *Order* number. However configure more than two database server practically not required.

## Performance
Performance is one of the key attribute while deciding the Data accessor component. The component perform better than Enterprise Library and Entity framework (Both Pure & Hybrid model).

Insert operation was performed to insert 100000 Records to a single table with 9 columns. 

![](https://s13.postimg.org/bwv0me7mv/compare.png)

**If you have any comments or suggestions, Please write to : skc.chy@gmail.com with subject line : AF.DataAccessor**




