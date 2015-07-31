#on old region

Edit cassandra.yaml 

	cluster name, listen_address, broadcast_address, seeds, snitch EC2MultiRegion

Edit cassandra-rackdc.properties

cqlsh> alter keyspace with replication only in current DC

WARNING: if you alter keyspace with replication in the new DC as well, you will loose the keyspace. In which case, just alter back the replication in keyspace and nodetool repair -pr <keyspace> to recover

#On new region			

Install from datastax AMI HVM (not the one from github as it does not raid0)

create new user and change password

sudo service cassandra stop

sudo service datastax-agent stop

Edit cassandra.yaml 

	cluster name, listen_address, broadcast_address, seeds, snitch EC2MultiRegion, auto_bootstrap: false

Edit cassandra-rackdc.properties

sudo rm -rf /var/lib/cassandra/data/system/*

sudo rm -rf /var/lib/cassandra/commitlog/*

sudo service cassandra start 

sudo service datastax-agent start 

cqlsh> create keyspace; create tables etc

#on old region

cqlsh> alter keyspace with replication in both old and new DC

#on new region

nodetool rebuild <old_dc_name>

run on each node
