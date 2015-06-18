To incorporate lambda architecture, we need a second storage than Cassandra. This second storge should be in the type of network file system e.g. amazon S3 or Hadoop's HDFS.

The data point is stored in a file text with Comma Separated Value format.
Sample of the data point in the file would be the following:

`N;v1.45C;1;26.25148;79.86157;0.06;2015-01-29@00:00:09;2;5;3;5;6;6;3;5;0;12.88`

The data in the second storage will be used to restore data in Cassandra in case of disaster happens.
it is also serve as a data storage for queries that are rarely executed. Frequently-executed queries should be served by Cassandra.