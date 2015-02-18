## Overview
This php-read-sample is a sample PHP program that read data from Cassandra. This application is communicating to Cassandra via Native Protocol. Therefore, it should be supported by Cassandra for quite sometime. Unlike, Thrift that is no longer supported by Cassandra.

## Parts
Only two parts for this php-read-sample

1. The PHP library to read via Native Cassandra Protocol.
   This library is under Cassandra directory in this project. It consists of two files Cassandra.php and Cassandra_Procedural.php. **DO NOT CHANGE OR MODIFY ANYTHING IN THIS PART!!!**

2. Read part.
   This part use the PHP library for Cassandra to do actual read to the data on cassandra. All the queries are specified here. Please note that all the queries are based on cql query standard. Mode details about CQL please click [here](http://www.datastax.com/documentation/cql/3.1/cql/cql_intro_c.html).

## To Run
You must have Web Server and PHP installed before. Afterward put the directory of php-read-sample in you document root directory of your web server. 
Open you browser and put the address for fulldata.php (to read full_data table on Cassandra) or lastdata.php (to read last_data table on Cassandra).