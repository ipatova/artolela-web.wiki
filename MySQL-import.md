# Introduction #
How to import Wiktionary database into your server MySQL database. 

# Download Project #
Download the project "artolela-web". Unzip it, e.g. to:
```
D:\artolela-web-master
```

# Create Database #
Open "Databases" on your server, e.g.

![](https://github.com/ipatova/my/blob/master/databases.png)

Create your own database, e.g.
```
pictures
``` 

# PhpMyAdmin #
Open your server control panel. Open PHPMYADMIN control panel, e.g. 

![](https://github.com/ipatova/my/blob/master/pma.png)

Log in PHPMYADMIN, by entering your server login and password. 

# Data Load #
Select your database in PhpMyAdmin left panel. Open the tab "Import" in PhpMyAdmin upper panel, e.g.

![](https://github.com/ipatova/my/blob/master/import.png)

Select file "sql/pictures.sql" in the directory, in which you unzip this project and click "Next". After some time this file will be processed, and the necessary tables appear in the database with the corresponding records.

# config.php #
Open directory in which you unzip this project. Select file "preparation/config.php". Change this file by your server login, server password, and name of database.