Storing all devices' data for one year in cassandra is not an option since it is very huge 900 TB for 100,000 devices.

Some strategy is needed. Since 80 % of all queries are for today's data, then today's data need to be in Cassandra for fast access by PHP. the one year full data will be kept as file.

The data calculation for Cassandra:
- 820 Bytes per data
- Every 10 seconds data received
- Only last 24 hours data are stored in cassandra

Total size per device for 24 hours = 820*6*60*24 = 7084800 bytes = 7MB
Total size for 100,000 devices = 7 MB * 100000 = 700 GB 


The calculation from AWS:
http://calculator.s3.amazonaws.com/index.html#r=SIN&s=EC2&key=calc-C537046A-8DC7-413A-9424-7C52892AADE0

There are 5 instances for EC2 and one S3 for storage.

EC2:
- 5 nodes m1.medium for cassandra total around 2.1 TB (about 3 replicas)
- 2 nodes c1.medium (each for PHP and Java)

S3:
- 1 instance of S3 3 TB


Total cost for AWS is 759.34 USD / month

the price include 75 TB data transfer in. 

 Let me know if you have other things in mind like for example Java will not be host at AWS.