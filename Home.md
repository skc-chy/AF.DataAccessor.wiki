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

Nuget package AF.DataAccessor is installed and below JSON file will be added in the project. 

`AFDataAccessor.json`

Right click on this file and set below property:

* `Build Action: Content`
* `Copy to Output Directory : Copy always`

![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataAccessor/Step6.PNG)


Open the file and Change server name, Initial Catalog, user id and password as per your environment. If you want to use windows authentication to connect sql server, then remove UserID & Password attribute.

`{`
  `"ConnectionStrings": {`
    `"AF":  "Server=My_SERVER;Database=mydatabase;User Id=YOUR_USER;Password=YOUR_PASSWORD;MultipleActiveResultSets=true",`
    `"AF2": "Server=My_SERVER;Database=mydatabase;User Id=YOUR_USER;Password=YOUR_PASSWORD;MultipleActiveResultSets=true"`
  `}`
`}`
                                                                                         


Now add Data access class in your project and decorate the class with Attribute AFDataStore and pass connection key into the attribute. here, connection key is AF which is default name, added with installation. you may change the connection key in AFDataAccessor.json file.

Inherit class AFDataStoreAccessor  in Data access class. 

![](http://i.imgur.com/QS12RKP.png)

Your application is now ready to connect database. 

Lets, do insert operation using this component. Create class to accept data from user through console and then send DTO object to data access class to insert record into table. 

![](http://i.imgur.com/hia6hZB.png)


The framework automatically close database connection after execution of sql command. 

It is very simple. Right ? Lets fetch records from database by creating data reader.

![](http://i.imgur.com/Ntt6srC.png)


After fill data into DTO object, remember to close data reader. Connection needs to keep alive to fetch data. hence the framework keep connection open until data reader is closed.

## Configure multiple Database server

The framework support to configure multiple database server. If your application has needs to connect multiple database for CRUD opertions then define these connection string in `AFDataAccessor.json` file

There is no upper limit on number of connection string in `AFDataAccessor.json` file                                               


## Performance
Performance is one of the key attribute while deciding the Data accessor component. The component perform better than Enterprise Library and Entity framework (Both Pure & Hybrid model).

Insert operation was performed to insert 100000 Records to a single table with 9 columns. 

![](https://s13.postimg.org/bwv0me7mv/compare.png)

**If you have any comments or suggestions, Please write to : skc.chy@gmail.com with subject line : AF.DataAccessor**




