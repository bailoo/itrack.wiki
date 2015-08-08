### GRANTING PERMISSION TO IP

GRANT ALL ON alert_session.* TO root@'1.22.173.147' IDENTIFIED BY 'mysql';

REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'root'@'1.222.173.147';

SHOW GRANTS FOR 'root'@'localhost';  

### INDEXING IN MYSQL  
create INDEX last_processed_time_key on last_processed_time(imei,account_id,type,routetype);