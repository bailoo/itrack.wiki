# Welcome to the itrack wiki!


## Getting Started
Some steps are needed to use iTrack. 

1. Install Apache Cassandra. When this project is created, Cassandra 2.0.9 was used. Cassandra can be installed on single-node cluster or multi-node cluster. For the sake of simplicity and for novice users, it is highly recommended to install Cassandra on single-node cluster. There are several resources on the internet to install Cassandra. Here are some of them:
   - [For All OS Systems (Recommended)](http://www.datastax.com/documentation/getting_started/doc/getting_started/gettingStartedIntro_r.html) 
   - [For Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-cassandra-and-run-a-single-node-cluster-on-a-ubuntu-vps)
   - [from Apache Cassandra Site](https://wiki.apache.org/cassandra/GettingStarted)

2. Create a keyspace in your Cassandra

3. Use the Schema in Database Schema Cassandra and create the two tables (in Cassandra table is usually called Column Family)

4. Clone the itrack project into your working environment. 

5. To Run gps-ingester-sample, just change the config.properties file in gps-ingester-sample/src/main/resources/ Setthe nodes with the ip address of your cassandra. also set they keyspace using the keyspace name that you created on step 2. Afterwards, just run SampleTest.java to insert 10000 sample data to Cassandra.

6. To read the data we use php-read-sample so that the data can be displayed on the web. To tun php-read-sample, we need to install the following on the machine where we want to run PHP:
   - Web Server (Apache, Nginx, or IIS)
   - PHP

7. Place php-read-sample directory to the root directory of your web server. Inside php-read-sample there are two php files fulldata.php to display data from gps_full_data table. The other file is lastdata.php to display gps_last_data.php. Read latency is around 500 rows per second.