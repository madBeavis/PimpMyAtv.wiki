# Foreward

Interacting with the command line MySql (or MariaDB) database through the command line is not for everyone.  Some experienced folks may like it, but it is definitely not ideal for newcomers or the lazy folks like me.

This write up is not about specifics, but will point you in the right direction via some googling to get things running efficiently for you.

You should know which database server that you use to run MAD on, i.e. MySql or MariaDB.  Your google searches will have to be adjusted accordingly.  I will assume you have a running database.  I will refer to MySql throughout the remainder of the document.

# My setup

I run MAD locally on a laptop running Mint as an operating system and replicate data up to a VPS.  Most running MAD utilize a VPS for scanning.  I don't worry about security on my laptop, I have big dogs and toys that go boom, so my scanning laptop is very safe.

For your database, you will want to have it setup on a SSD whether it be on a VPS or locally.

Replication is an advanced topic that took me many months to setup in a reliable manner.  Most likely due to me learning along the way.  It is not something you want to do unless you can't avoid it.  I do it only because I have crappy internet that won't allow a VPS based MAD setup.

# Programs

I mainly use a windows 10 laptop to manage my MAD laptop.  I connect to the db on my MAD laptop with a program called HeidiSQL.  Get it off the [website](https://www.heidisql.com).  It works rather well and who doesn't appreciate someone that writes programs in Delphi.

Since I do some management on my MAD laptop, researched free options but settled on running HeidiSQL utilizing wine.  Depending on your distro, wine may come with it.  I didn't have much luck with old wine that came with my distro, so I had to upgrade to latest.  Due to the variances in distros, you will have to google "install latest wine ubuntu 20.04" (substitue your distro name accordingly).

For fancier queries utilizing joins, I use Microsoft Access as I already own it.  I setup some odbc connections, link the tables and start designing queries (that will likely end up as views in the db).  There are other paid options such as NaviCat (I use the sqlite version and it is nice).  If you don't own anything suitable, you can investigate openoffice or equiavalent.

# Security

I am going to assume that you have run the `mysql_secure_installation` command properly.  There are many things to consider, so do through investigation via googling.

I will also assume that you have looked into a firewall, whether it be iptables, ufw or and equivalent.  UFW is easy to use and there is plenty of help on google for getting things setup properly.

Out of the box, MySql only allows connections from localhost.  Get it setup by googling something along the lines of "allow remote mysql connections".  You will need to edit some config files and setup your usernames properly.

Take your time reading how to harden your setup, you never know who will try to hack your VPS.

# Using HeidiSQL examples

Being a gui, things are simpler than command line.  Say you want to clear quests for a rescan after an event starts.  Navigate to the trs_quest table, right click on it and choose "Empty Table(s)" to delete all the records in it.

You will still have to write some sql for MAD tasks, but things are simpler.  Say you want to clean up your pokemon table and delete all pokemon older than a day.  For those new to sql, I would recommend using a select query first to inspect the data and then deleting from the grid even though it will be slower than a straight delete query.  It makes sense to build up to delete queries, with select first you can view the data and make sure the data is indeed what you want to delete prior to committing to the deleting of data.

Make sure you are on the correct database in the gui and switch to the "Query" tab.  Start by typing "delete from pokemon where pokemon".  Next type a period (".").  After a pause, along the same lines as intellisense, HeidiSQL will popup a list of the fields in the pokemon table (you can also make the list show by using ctrl-spacebar).  Start typing "disappear_time" and it will narrow down options and press enter to complete it.  Type " < now", press ctrl-spacebar and it will show the correct form of the command, i.e. "now()".  You can also consider using the date_sub or date_add function to adjust for your reference to utc.  Since I use replication (too many deletes at a time clogs it up) or for just viewing a few records I use the "limit" command.  So type " limit 100;", which will only show the first 100 records.  So you should end up with the command "DELETE FROM pokemon WHERE pokemon.disappear_time < NOW) LIMIT 100".  To execute it, right click on the query window and choose "Run".  Assuming all goes well you should end up with something along the lines of "/* Affected rows: 100  Found rows: 0  Warnings: 0  Duration for 1 query: 0.000 sec. */" in the logs.  If you had a fat finger and caused an invalid query, you will get an alert box that may or may not help you diagnose where the error is.

# Backing up your database

Always backup your database, you don't want to lose all your hard work.  Monster spawns and quests will be found again, but all your settings are there so do backups unless you like starting from scratch.  Google "backup mysql database using mysqldump" and find one you like.  You can do manual backups or utilize cron jobs to help automate the tasks, again, google is your friend.

# Optimizing your database

I won't go into much detail here, but after large deletes or if queries have slowed down due to index issues, you should optimize your database.  Google "optimize mysql database mysqlcheck" to find examples on how to accomplish it.