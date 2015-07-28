#Region 1: ap-southeast

itrackcass0: 52.74.33.255: Cassandra Node 0

itrack: 52.74.144.159: VTS App Server (ecodrivesolution.com)

#Region 2: us-east

ic1: 54.152.30.69 (EIP): Cassandra Node 1

ic2: 52.2.31.119: Cassandra Node 2

vts: 52.3.186.189 (EIP): VTS App Server

#Migrate

Step 1: Nodes ic1, ic2, itrackcass0 in 1 Multi Region cluster with 1 data replica on each node. 


Step 2: On itrack (ecodrivesolution.com) PHP api change ip address to 54.152.30.69. Test if we are able to read most recent data which the listener (running on itrack) is currently writing to itrackcass0


Step 3: Change listener IP address (running on itrack) from itrackcass0 to ic1. Test again for reading most recent data


Step 4: Install listener and vts application server on vts. Configure listener ip address as ic1. 


Step 5: Configure 1 test device to write to new listener on vts. Test. 


Step 6: Configure existing 100 devices (which currently write to itrack listener) to write to vts listener. Test.


Step 7: Configure more devices to write to vts listener

