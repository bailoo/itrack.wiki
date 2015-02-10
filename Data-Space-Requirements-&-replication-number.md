This page is to give a description of how big the required space for implementing this system.
There are two data for this system full data and last data.

For each Full Data the size on Cassandra around 820 Bytes
For each Last Data the size on Cassandra around 984 Bytes

The following calculation is based on the assumptions:
- 1,000,000 GPS Device 
- each device send data every 10 seconds, 6 times every minute
- Data will be kept for 1 year (365 days)

Total Data = (820 + 984) * 6 * 60 * 24 * 365 = 5689094400 Bytes / year ~ 6 GB / year

For replication factor = 3
Space for 100,000 devices = 6 GB * 100,000 * 3 = 1800 TB

We will need to implement the Lambda architecture here. Older data will go on cheaper and slower storage and more recent data will go on costlier and faster storage. 

Cost of storing 1800 TB on Amazon = ?
http://aws.amazon.com/s3/pricing/
Cost of storing 1800 TB = 

Estimate Monthly cost of writing 150 TB = 
http://calculator.s3.amazonaws.com/index.html

The calculation above is just rough space estimation. Some overhead might occur but most probably it  won't be significant.

Please note that by default Cassandra already apply data compression  on its tables. the size above was calculated based on the size on compressed Cassandra table.

Cassandra is best operated on multi-node cluster, especially on production. This is to provide load balancing and also fault-tolerant. the number of node in Cassandra cluster may varied from 2 to, theoretically, unlimited.
For development purpose, single-node cluster is enough. For production environment it is recommended to have at least 3 nodes in Cassandra cluster. It is just rule of thumb. But the general rule is to find optimum number based on the available budget and the data criticality. 