# Lab Assignment 7
# Introduction to MEAN Application Development using Mongo DB, Node and Angular
By Bharani Yellanki(class id = 27) and NagaBabu Chilkuri(class id = 4)


## Introduction:

The objective is to create a web application using MEAN technology to create a Customer Data Management System, and to perform CRUD operations on customer's data.

## Design/Implementation:

This are the following technologies/tools used in this project. 
* **WebStorm IDE**
*  **npm**
*  **Node**
*  **Angular**
*  **Expressjs**
*  **Mongodb**


To achieve the above, we have created create, edit, detail and home components:

### Create Component:
Adding a new user in the database is done through this component. Fields such as First Name, Last Name, Customer ID, Email ID, Phone Number, City and Gender are to be provided. Clicking on submit saves the data to MongoDB under the collection 'customers'.

![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/mainpage.PNG)

![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/add-1.PNG)

![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/add-2.PNG)

### Edit Component:
A customers data can be updated using this component, upon clicking on save the data gets updated in the database as well. 
Changed the email id of customer
Before edit:
![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/edit-cust.PNG)
After edit:
![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/edit-after.PNG)
Update is reflected in Database:
![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/mongodbedit.PNG)

### Detail Component:
All of the customers and their respective data can be viewed under this tab.

All customers:
![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/view.PNG)

Specific customer:
![](https://github.com/bharaniy/CustomerDataManagement/blob/master/Documentation/view-cust.PNG)

Contribution:
We both contributed equally, created MongoDB and performed all CRUD operations individually.

