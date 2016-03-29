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

##Creating a Bootfile

boot.php is an important file in kiwipie. This file sets all global variables used in kiwipie. Boot.php must be placed in two places: the root directory of the web application and the cron directory. Below are the different variables that need to be set and their meanings:

+ _SBASE
+ _KEY
+ _SECRET
+ _ROOT_
+ _BASE
+ _DBHOST
+ _DBUSER
+ _DBPASS
+ _DBNAME
+ _NETURL
+ _MNETURL
+ _BOOKURL
+ $rss->cache_dir

