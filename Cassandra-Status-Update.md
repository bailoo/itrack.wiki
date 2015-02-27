We have installed Cassandara on 2 nodes with replication factor 1 and inserted around 19 million records corresponding to all VTS devices for 1 day.

Using CQL copy command from and to csv  
Write only throughput = 4k records /s (approx)  
Read only throughput = 3k records /s (approx)  
Combined Write / Read through = To be done

Write Latency = 0.02 ms  
Read Latency = 0.3 ms  
Space taken per record = 50 bytes (approx) 
SSTable compression ratio = 0.34  
So with replication factor = 3 we will not get any effective compression

