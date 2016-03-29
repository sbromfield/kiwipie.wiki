## Getting started
Before you can install kiwipie, you need to have a few things set up:
+  Crestron Roomview Fusion 
+  Wowza Streaming Server
+  A Linux server
    +  Mysql
    +  php5

## Setting up the database
The first thing you need to do is create a database. After logging into your mysql server, create a database for kiwipie.
 
``create database DATA-BASE-NAME;``

 Next, the tables for the database need to be created. In the setup folder, you will find a portal.sql file. You must import this file into your mysql database. This can be done via the command below. 

``mysql -u username -p DATA-BASE-NAME < portal.sql ``
