## PostgreSQL

Tested with PostgreSQL 9.1/9.3 and PostGIS 2.1.

## Installation

Basic Ubuntu based distro recommended installation:

```bash
sudo aptitude install postgresql-9.3
```
or see instruction for your distribution [here](http://www.postgresql.org/download/)

## Create user and database
The user name we are using in the examples below is "dbadmin", but feel free to user any user name you prefer, as long as you remember to substitute properly wherever it appears in the next steps.

Switch system user to postgres
```bash
sudo su postgres
```

Enter psql tool
```bash
psql
CREATE USER dbadmin WITH PASSWORD 'YOURPASSWORD';
CREATE DATABASE dataportal;
GRANT ALL PRIVILEGES ON DATABASE dataportal TO dbadmin;
\q
```

## PostGIS

In order to handlegeospatial data, we use the PostGIS library.

Basic Ubuntu based distro recommended installation:

```bash
sudo aptitude install postgis
```
or
```bash
sudo add-apt-repository ppa:ubuntugis/ppa
sudo apt-get install postgresql-9.3-postgis-2.1
```
See instruction for other distributions [here](http://postgis.net/install).

## PostgreSQL Extensions
You may need to install `postgresql-9.3-postgis-scripts` and `postgresql-contrib-9.3` or distribution equivalents to execute the commands below.  
Enable PostGIS and hstore extensions on the database:
```bash
sudo su postgres
psql -d dataportal -c "CREATE EXTENSION postgis;"
psql -d dataportal -c "CREATE EXTENSION hstore;"
```

## Allow connections
Adjust PostgreSQL [pg_hba.conf](http://www.postgresql.org/docs/9.1/static/auth-pg-hba-conf.html) file to reflect your setup (on Ubuntu `/etc/postgresql/9.3/main/pg_hba.conf`). The content of the file will vary depending on the location of the web application and the database. Don't forget that JDBC connects using TCP/IP so your file must have a line to accept those.

Example for 127.0.0.1 :
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
```
says to accept TCP/IP connections from 127.0.0.1 for all users, on all databases using username/password (md5 encrypted).

Example for local :
```
local   dataportal      dbadmin         trust
```
says to accept local connections from dbadmin, on dataportal database using no password. Useful to use with psql tool.

Save and restart postgres:
``sudo service postgresql restart``

Do not forget that
 > The first record with a matching connection type, client address, requested database, and user name is used to perform authentication. There is no "fall-through" or "backup": if one record is chosen and the authentication fails, subsequent records are not considered. If no record matches, access is denied.

## Create database structure
The easiest way to create the database structure is to apply a database migration through the [lontra-harvester-cli](https://github.com/WingLongitude/lontra-harvester/wiki/Command-Line-usage). It is also possible to use Liquibase [directly](https://github.com/WingLongitude/liger-data-access/wiki/Liquibase).

### Geospatial columns
In order to keep everything simple specially testing, we decided not to include geospatial columns in Liquibase managed structure. The downside of this choice is that those columns need to be created manually ([Issue #28](https://github.com/WingLongitude/liger-data-access/issues/28)).
Create geospatial columns in the database structure:
```bash
wget https://raw.githubusercontent.com/WingLongitude/liger-data-access/master/src/main/resources/script/occurrence/create_geospatial_columns.sql
sudo su postgres
psql -d dataportal -W -f create_geospatial_columns.sql
exit
```

### Users
It's a good idea to create a read-only user for the [Explorer](https://github.com/WingLongitude/explorer):
```bash
wget https://raw.githubusercontent.com/WingLongitude/liger-data-access/master/src/main/resources/script/occurrence/users_grants.sql
sudo su postgres
psql -d dataportal -W -f users_grants.sql
exit
```