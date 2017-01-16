### WEB SERVICES DETAIL -ITC   
Aditi-2=>	http://aditigps.com/jsp/Service.jsp?user=parasmaniroadlines&pass=123456      	

Dsmsoft =>	http://traccia.in/wstraccia/service.asmx  	  

Newwaves=>	http://fleetradar24x7.com/android/triplogtpt.php?imei="+vehicleNoString+"&sdt="+startdateGMT1+"&edt="+enddateGMT1  

Riddhi=>	http://118.67.240.88:5009/Service.asmx  

Rivigo=>	http://clientapi.rivigo.com/itc/runningvehicles  

Trimble=>	http://210.210.24.103:8080/SSJS/service/user/json/locationDetails/thirdPartyDataTF?key=KAP5345  

Elixia=>	http://elixiaspeed.com/modules/api/vts/api.php?action=getvehicledata&jsonreq={\"userkey\":\"2d334efa1ea067ff495ebfaed6bb2c8863becdfb\",\"searchstring\":\""+vehicleNoString+"\",\"pageindex\":\"1\",\"pagesize\":\"2\"}"  

FreshExpress=>	http://api.telematics4u.com/TelematicsRESTService/services/ServiceProcess/getAssetLiveByVehicle?UserId=telematics&Password=telematics@2014&VehicleNo="+vehicleNo  

NovireSheetal=>	http://webservice.noviretechnologies.com/ws3/rest/controller/services/%20%7Bmethod:%22ref_CurrentStatusDataSendWF%22,username:%22sheetal_user%22,password:%22vahan7886%22%7D/%7BvehicleNo:%22"+vehicleNo  

AxesTrack=>	http://www.vehicletrack.biz/api/vehlastlocation?token=SZOD53OQYO&vehname="+vehicleNo  

BlackBox=>	http://www.vehicletrack.biz/api/vehlastlocation?token=R98OTD9MON&vehname="+vehicleNo    

Fleetox=>	http://vtrackgps.com/vehicleLatestPositionService/?apiKey=E59DEC71FC9C8FAFC3C331E9E7329&vehicleId="+vehicleNo  

FleetVigil=>	http://118.67.240.88:5009/Service.asmx  

FliTrack=>	http://track24.in/jsp/Service_v.jsp?user=123mother&pass=123mother  

RoseMerta=>	http://203.122.58.217/devicelist/WebService1.asmx  

TMW=>	http://cosmicagps.in/external/api/v2/vehicle/sonai/"+vehicleNo  


# VENDORS DETAIL -

### 1.ADITI (REST API):  
http://parasmani.adititracking.com/track/basic_tracking_data.php?show_stopped=true&show_idling=true&show_moving=true&show_inactive=true&show_unreachable=true&user_id=5243&order_by=0&order_type=1&show_alert=true&user_name=parasmaniroadlines&hash_key=NIWAMPWZTNBQGIGD  

### 2.NOVIRETECH (REST API) :  

http://webservice.noviretechnologies.com/ws3/rest/controller/services/%7Bmethod:%22ref_RealTimeDataFetch%22,username:%22esquire_user%22,password:%22welcome%22%7D/%7Bfrom_dateTime:%2221082015103100%22,to_dateTime:%2221082015104100%22,vehicles:%22%27KA21A5294%27,%27KA21A5295%27%22%7D

http://webservice.noviretechnologies.com/ws3/rest/controller/services/%7Bmethod:%22ref_RealTimeDataFetch%22,username:%22raman_itc%22,password:%22novire1308%22%7D/%7Bfrom_dateTime:%2209072015163000%22,to_dateTime:%2209072015163400%22%7D  


### 3. NEW WAVES (REST API) :  
http://fleetradar24x7.com/android/triplogtpt.php?imei=861001005344862&sdt=2015-07-24%2022:30:00&edt=2015-07-27%2009:54:26  

### 4. SQS (REST API) : 
http://tracker24.in/getlastdata.jsp?opr=getalldatabydate&username=sidanth&password=123456&dname=TN45AT5155&date1=2015-07-09%2016:00:00&date2=2015-07-09%2023:10:00  

### 5.RIDDHI (SOAP API) :  
http://220.226.105.72/RtrackWebservice/track.asmx  

### 6.ARYA OMNITALK (SOAP API)  
http://118.67.240.88:5009/Service.asmx  


### 156 table  
+----------------------------+---------------+  
| gps_vendor_name            | gps_vendor_id |  
+----------------------------+---------------+    
| eTrans Solutions Pvt. Ltd. |             4 |  
| IESPL                      |          NULL |  
| Omnitalk                   |            15 |  
| Noviretech                 |            16 |    
| RIDDHI INFO.               |             3 |    
| SQS Technology             |             9 |  
| ADITI TRACKING             |             8 |  
| NEW WAVES                  |            13 |  
| NovireTechnologies         |            10 |  
+----------------------------+---------------+     

### 147 table  
+-----+------------+---------------------+  
| sno | vendor     | last_time           |  
+-----+------------+---------------------+  
|   1 | omnitalk   | 2015-08-06 00:00:00 |  
|   2 | newwaves   | 2015-08-06 00:00:00 |  
|   3 | aditi      | 2015-08-06 00:00:00 |  
|   4 | riddhi     | 2015-08-06 00:00:00 |  
|   5 | noviretech | 2015-08-06 00:00:00 |  
|   6 | sqs        | 2015-08-06 00:00:00 |  
+-----+------------+---------------------+  


### GROUP10  
https://findyourvehicle.in/TrackSys/getLiveDatas?userName=jsm&imei=358266018046974,359011033582416,359011033507801,359853005714497,359853007014011,359011030596393,359011032127643,358266018793773,358266018817556,359011033582580,359011033580022,359011031760592,358266018785860,359853007016271  


### NOVIRETECH -JAGJEET MARKETING  

http://webservice.noviretechnologies.com/ws3/rest/controller/services/ 
{method:"ref_RealTimeDataFetch",username:"jagjeet_user",password:"welcome"}/ 
{from_dateTime:"15102015171100",to_dateTime:"15102015172100",vehicles:"'KA53A3476','KA53A3477'"}     


### NOVIRETECH -Unique Clearing  

http://webservice.noviretechnologies.com/ws3/rest/controller/services/ 
{method:"ref_RealTimeDataFetch",username:"unique_user",password:"welcome"}/ 
{from_dateTime:"15102015172500",to_dateTime:"15102015173500",vehicles:"'NL01L0014','NL01L0017'"}    


### SOAP TESTER  
http://www.plumvoice.com/soaptester/  

