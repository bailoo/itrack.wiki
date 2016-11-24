There are three ways to export/import data from/to Cassandra:

1. the COPY Command
   This copy command is only available in cqlsh. If you don't know cqlsh, here is [some explanation](http://www.datastax.com/documentation/cql/3.1/cql/cql_reference/cqlsh.html). It is the most commonly used method to do export/import data because it is available for free and does not require setup for other software. This method can handle CSV or TSV files. Details on how to use this command can be read [here](http://www.datastax.com/documentation/cql/3.1/cql/cql_reference/copy_r.html).

2. Apache Sqoop
   This option unfortunately only available for Datastax Enterprise Edition (DSE) and not for community edition. The sqoop in DSE is specially modified for export/import on Cassandra.

3. ETL Tools
   This option is also not free. It requires some softwares to do the export/import data. Some ETL tools that can do this are Jaspersoft, Talend and Pentaho.  


COPY airplanes
(name, mach, year, manufacturer)
 TO 'temp.csv'

