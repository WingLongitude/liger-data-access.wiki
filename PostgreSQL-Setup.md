## PostgreSQL

In order to persist data, we are using PostgreSQL.

Tested with PostgreSQL 9.1/9.3 and PostGIS 2.1.

## Installation

Basic Ubuntu based distro recommended installation:

-    ``sudo aptitude install postgresql-9.3``
-    ``sudo su - postgres``
-    ``psql``
or see instruction for your distribution [here](http://www.postgresql.org/download/)

The user name we are using in the examples below is "dbadmin", but feel free to user any user name you prefer, as long as you remember to substitute properly wherever it appears in the next steps.
On the postgres command line tool:
-    ``create database dataportal;``
-    ``create user dbadmin with superuser password 'YOURPASSWORD';``
-    ``grant all privileges on database dataportal to dbadmin;``
-    ``\q``

Edit the > /etc/postgresql/9.3/main/pg_hba.conf > file adding the following line, to allow your dbadmin user access to the database:

``local   dataportal      dbadmin         trust``

Save it, close it and restart postgres:

``sudo service postgresql restart``

Now you should be able to have the user dbadmin access the dataportal user through liquibase, directly with jdbc or using psql command line tool.

## PostGIS

In order to process geospatial data, we use the postgis library.

Basic Ubuntu based distro recommended installation:

-    ``sudo aptitude install postgis``
