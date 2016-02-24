### LOG ALERT DETAIL
ID : logalert14@gmail.com  
Pass: log123414  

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



## TESTING IOS www.itracksolution.com  
FlowRate, Dispensing1, Dispensing2, Dispensing3  

Filenames :  

Accountfeature :  

ALTER TABLE  `account_feature` ADD  `field47` INT NULL DEFAULT  '0' AFTER  `field46` ,  
ADD  `field48` INT NULL DEFAULT  '0' AFTER  `field47` ,  
ADD  `field49` INT NULL DEFAULT  '0' AFTER  `field48` ,  
ADD  `field50` INT NULL DEFAULT  '0' AFTER  `field49`;  

UPDATE  `iespl_vts_beta`.`account_feature` SET  `field47` =  '1',
`field48` =  '1',
`field49` =  '1',
`field50` =  '1' WHERE  `account_feature`.`serial` =1;  


INSERT INTO  `iespl_vts_beta`.`feature_mapping` (
`feature_id` ,
`field_name` ,
`feature_name` ,
`feature_type` ,
`create_id` ,
`create_date` ,
`edit_id` ,
`edit_date` ,
`status` ,
`remark`
)
VALUES (
'47',  'field47',  'flowRate',  'hw',  '1',  '2016-01-13 00:00:00', NULL , NULL ,  '1', NULL
), (
'48',  'field48',  'dispensing1',  'hw',  '1',  '2016-01-13 00:00:00', NULL , NULL ,  '1', NULL
), (
'49',  'field49',  'dispensing2',  'hw',  '1',  '2016-01-13 00:00:00', NULL , NULL ,  '1', NULL
), (
'50',  'field50',  'dispensing3',  'hw',  '1',  '2016-01-13 00:00:00', NULL , NULL ,  '1', NULL
);  


UPDATE  `iespl_vts_beta`.`usertype_mapping` SET  `feature_id` = '1,2,3,4,5,9,10,12,13,14,15,16,17,18,19,22,23,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49,50' WHERE `usertype_mapping`.`sno` =1;  


ALTER TABLE  `io_assignment` ADD  `flowRate` INT NULL DEFAULT NULL AFTER  `status`;  
ALTER TABLE  `io_assignment` ADD  `dispensing1` INT NULL DEFAULT NULL AFTER  `flowRate`;  
ALTER TABLE  `io_assignment` ADD  `dispensing2` INT NULL DEFAULT NULL AFTER  `dispensing1`;  
ALTER TABLE  `io_assignment` ADD  `dispensing3` INT NULL DEFAULT NULL AFTER  `dispensing2`;  


CoreDb.php  
getFeatureCount - ordinal position < 25  

getIoAssignmentFnameListNextNew - ordinal position < 25  

getFeatureNameArr  < 25

getIoAssignmentFnameListNext  <25

getFieldStringAccountFeature - change 46 to <50  
 


FlowRate => UPL
Dispensing => motherdairy