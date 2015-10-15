http://api.wpdvlpr.com/trunclastlog/lastloginMySQL  

Analytical -115 server  
sudo rm -rf /mnt/itrack/beta/src/php/gps_report/231/master  

Application-189 server  
sudo scp -i /mnt/upload/iTrack.pem -r /mnt/itrack/beta/src/php/gps_report/231/master    ubuntu@54.175.45.115:/mnt/itrack/beta/src/php/gps_report/231/  


### VTSINFO  
mysql -u bailoo -h itrackdb.c4pqfsdaiccz.us-east-1.rds.amazonaws.com -p  

SELECT DISTINCT vehicle_assignment.device_imei_no,vehicle.vehicle_name, vehicle_grouping.account_id FROM vehicle,vehicle_grouping,vehicle_assignment WHERE vehicle.vehicle_id = vehicle_assignment.vehicle_id AND vehicle_assignment.vehicle_id = vehicle_grouping.vehicle_id AND vehicle_assignment.device_imei_no IN('IMEI') AND vehicle.status=1 AND vehicle_assignment.status=1  


INSERT INTO `iespl_vts_beta`.`hdfc_imei` (
`device_imei_no` ,
`vehicle_name` ,
`max_speed`
)
VALUES 
('865733021565221','DL12 CG 0276','80'),
('865733021567383','MH 43 X 7920','80');

