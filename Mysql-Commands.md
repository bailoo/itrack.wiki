### GRANTING PERMISSION TO IP

GRANT ALL ON alert_session.* TO root@'1.22.173.147' IDENTIFIED BY 'mysql';

REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'root'@'1.222.173.147';

SHOW GRANTS FOR 'root'@'localhost';  

### INDEXING IN MYSQL  
create INDEX last_processed_time_key on last_processed_time(imei,account_id,type,routetype);  


### #### GET QUERY RESULT INTO FILE - (EX:VEHICLE REGISTRATION DATE)  
SELECT vehicle.vehicle_name,vehicle_assignment.create_date, vehicle_assignment.edit_date from vehicle,vehicle_assignment,vehicle_grouping,account where vehicle.vehicle_id=vehicle_assignment.vehicle_id AND vehicle.status=1 and vehicle_assignment.status=1 AND vehicle_grouping.vehicle_id=vehicle.vehicle_id and vehicle_grouping.account_id=account.account_id AND account.account_id=1547 INTO OUTFILE 'D:\\itc_vehicles.csv' FIELDS TERMINATED BY ',' ENCLOSED BY '"' LINES TERMINATED BY '\n';   

### CASSANDRA PREPARED STATEMENT  
https://datastax.github.io/python-driver/api/cassandra/cluster.html  
