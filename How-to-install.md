## Getting started
Before you can install kiwipie, you need to have a few things set up:
+  Crestron Roomview Fusion 
+  Wowza Streaming Server
+  A Linux server
    +  Mysql
    +  php5
    + Apache

## Setting up the database
The first thing you need to do is create a database. After logging into your mysql server, create a database for kiwipie.
 
``create database DATA-BASE-NAME;``

 Next, the tables for the database need to be created. In the setup folder, you will find a portal.sql file. You must import this file into your mysql database. This can be done via the command below. 

``mysql -u username -p DATA-BASE-NAME < portal.sql ``

##Creating a Bootfile

boot.php is an important file in kiwipie. This file sets all global variables used in kiwipie. Boot.php must be placed in two places: the root directory of the web application and the cron directory. Below are the different variables that need to be set and their meanings:

+ _SBASE
    + The location of the compiled smarty template files. This should be a folder in which the apache user can write too. 
+ _KEY
    + This is for the LTI authentication. The consumer and provider have some predefined relationship via a consumer key and shared secret that are used to sign any messages passed between systems. This variable is the consumer key.
+ _SECRET
    + This is for the LTI authentication. The consumer and provider have some predefined relationship via a consumer key and shared secret that are used to sign any messages passed between systems. This variable is the secret key.
+ _ROOT_
    + This is the web address of the application index. For example, "http://www.myserver.com"
+ _BASE
    + This is the local path to the application folder. This will most likely be "/var/www/" or "/var/www/html". 
+ _DBHOST
    +This is the host location of the mysql server.
+ _DBUSER
    + This is the database user which is needed to get access to the database that runs kiwipie.
+ _DBPASS
    + This is the database password needed to get access to the database.
+ _DBNAME
    + The name of the database to be used for kiwipie.
+ _NETURL
    + The RTMP address for your wowza videos. For example 
``rtmp://[wowza-address]:1935/vod/_definst_/``
+ _MNETURL
    + The HLS url for your wowza videos. For example,
``http://[wowza-address]:1935/vod/_definst_/`` 
+ _BOOKURL
    + The root web address of where all your video thumbnails are stored. 
+ $rss->cache_dir
    + This option sets the folder in which the rss feeds from roomview will be cached. If you run the kiwipie cron jobs as a non root user, be sure that user can write to this folder.

##Setting up your cron jobs
Kiwipie uses cron jobs to import videos into the database. A cron job must be set up to run the xml2.php file in the cron folder.

To add a cron job to run as root you can execute the following command.

``sudo crontab -e``

Below is an example of a cron job that's run as root at the start of every hour.

``
00 * * * * /usr/bin/php /var/www/html/cron/xml.php
``

[Next Step: Setting up the LTI](https://github.com/sbromfield/kiwipie/wiki/Setting-up-the-LTI)