# Introduction
## Pillars of Gisgraphy:
### 1.Gisgraphy Project or repository
### 2.PostGresSQL with PostGis Support
### 3.Solr Apache

### Uses:
1. We can directly query postgressql (after knowing database and its structure) to fetch location and its attributes.This will helpful when we query directly from database
1. For curl or http request we use Gisgraphy webservice url or Solr Apache. Only difference in Solr we only access location details using location name.

### Push and Pop Data:
1. We can Push data both in Postgres sql and Solr. Currently we have code in PHP to push the data
1. We can Pop data from postgres .Currentl we have code in both PHP and Java to pull Location. 

# Requirement:
There is a two basic requirement of gisgraphy:  
1. Junction (Chauraha)  
1. Road (full road and its length)  

### Open Postgres SQL Database:  
Type the following command on the Terminal (Ubuntu Linux)  
sudo -i -u postgres  
psql -d postgres  
\connect gisgraphy  
Exit out of the PostgreSQL prompt by typing:\q  
\list or \l: list all databases  
\dt: list all tables in the current database  
to describe table : \d+ road  
For more information:https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-14-04  

## Junction:
Database Table:Road
Structure:
id (bigint  not null)  
name ( character varying(200)  not null)  
location (geometry  not null )  
source (character varying(255) not null)  
timezone ( character varying(40))  
countrycode (character varying(3))  
adm1code ( character varying(20))  
adm2code (character varying(80))  
adm3code ( character varying(20))  
adm4code ( character varying(20))   
featureid ( bigint  not null)  
modificationdate (timestamp without time zone)  
adm1name (character varying(200))  
adm2name (character varying(200))  
adm3name (character varying(200))  
adm4name (character varying(200))  
asciiname (character varying(200))  
elevation (integer)  
gtopo30 (integer)  
population (integer)  
featureclass (character varying(4))  
featurecode (character varying(10))  
adm (bigint)  

Indexes:  
    "road_pkey" PRIMARY KEY, btree (id)  
    "road_featureid_key" UNIQUE CONSTRAINT, btree (featureid)  
    "roadadm1codeindex" btree (adm1code)  
    "roadgisfeaturecountryindex" btree (countrycode)  
    "roadgisfeatureidindex" btree (featureid)  
Foreign-key constraints:  
    "fk637222053aef83d26f340" FOREIGN KEY (adm) REFERENCES adm(id)  


***
Tables Column Defination:  
**location (geometry  not null):** Location must be in long,lat  in geom format with Spatial Reference _**SRID=4326  **_
* A Spatial Reference System Identifier (SRID) is a unique value used to unambiguously identify projected, unprojected, and local spatial coordinate system definitions. These coordinate systems form the heart of all GIS applications.  
For more please see table : TABLE SPATIAL_REF_SYS  
and follow:_https://en.wikipedia.org/wiki/SRID _   
In PHP to insert in location column:_'SRID=4326;POINT('.$lng_new.' '.$lat_new.')'_  
