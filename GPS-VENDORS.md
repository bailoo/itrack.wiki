### BLACK BOX  
Main person in loop :  Shyamal, Bhavnesh  
Data Mode : Listener app (Blackbox)

### LOCANIX  
Main person in loop :  Baburam mistry
Data Mode : Rest api (URL : http://www.itracksolution.com/src/php/uploadItrackJsonData.php)  
sunrise transport

### NOVIRETECH  (ITC/ICICI)  
Main person in loop :  Shyamal, Bhavnesh  
Data Mode : Webservice (noviretech)  


### FLEETOX  
1. Vehicle Reg. No. - RJ31G6392

2. Web Service URL -  http://vtrackgps.com/vehicleLatestPositionService/?apiKey=E59DEC71FC9C8FAFC3C331E9E7329&vehicleId=RJ31G6392

3. Frequency of Data - 30sec.  

4. Customer  - Saras Dairy Hanumangarh Rajasthan  

In case of query please call Ravi at 92140-82127    

### SONAI COOP TANKERS   
Person : Suman ji  

### 1.TrackMyWheel - CosmicGPS
###  COSMIC GPS PROTOCOL   
http://cosmicagps.in/external/api/v2/vehicle/sonai/868683020153577

### 2.EzeeTracker  
Mr.Chandrashekhar Iyer  
http://cosmicagps.in/external/api/v2/vehicle/sonai/868683020153577  

Format：$$(2 Bytes) + Len(2 Bytes) + IMEI(15 Bytes) + | + AlarmType(2 Bytes) + GPRMC + | +
PDOP + | + HDOP + | + VDOP + | + Status(12 Bytes) + | + RTC(14 Bytes) + | + Voltage(8 Bytes)
+ | + ADC(8 Bytes) + | + LACCI(8 Bytes) + | + Temperature(4 Bytes) | +Mile-meter+| +Serial(4
Bytes) + | + Checksum (4 Byte) + \r\n(2 Bytes)  

RELEVANT PARAMETERS  
alarm type : (only consider in case of heart beat or interval)  
0888 -heart beat  
AA -interval  

GPRMC data format  :  
1    = UTC of position fix  
2    = Data status (V=navigation receiver warning)  
3    = Latitude of fix  
4    = N or S  
5    = Longitude of fix  
6    = E or W  
7    = Speed over ground in knots  
8    = Track made good in degrees True  
9    = UT date  
10   = Magnetic variation degrees (Easterly var. subtracts from true course)  
11   = E or W  
12   = Checksum  

DATA :
RTC - Datetime   

Voltage -


### Webservice ALL - 

### WebserviceITC_Aditi  
http://aditigps.com/jsp/Service.jsp?user=toefl&pass=123456  

URL url = new URL("http://parasmani.adititracking.com/basic_tracking_data.php?show_stopped=true&show_idling=true&show_moving=true&show_inactive=true&show_unreachable=true&user_id=5243&order_by=0&order_type=1&show_alert=true&user_name=parasmaniroadlines&hash_key=MXVAKLEXMFSZNJVW");			

### WebserviceITC_Dsmsoft  
http://traccia.in/wstraccia/service.asmx

### WebserviceITC_Groupten  
https://findyourvehicle.in/TrackSys/getLiveDatas?userName=jsm&imei="+vehicleNoString;


### WebserviceITC_Newwaves  
http://fleetradar24x7.com/android/triplogtpt.php?imei="+vehicleNoString+"&sdt="+startdateGMT1+"&edt="+enddateGMT1;


### WebserviceITC_NovireJagjeet  
http://webservice.noviretechnologies.com/ws3/rest/controller/services/%7Bmethod:%22ref_RealTimeDataFetch%22,username:%22jagjeet_user%22,password:%22welcome%22%7D/%7Bfrom_dateTime:%22"+startdate1+"%22,to_dateTime:%22"+enddate1+"%22%7D";


### WebserviceITC_NovireUnique  
http://webservice.noviretechnologies.com/ws3/rest/controller/services/%7Bmethod:%22ref_RealTimeDataFetch%22,username:%22unique_user%22,password:%22welcome%22%7D/%7Bfrom_dateTime:%22"+startdate1+"%22,to_dateTime:%22"+enddate1+"%22%7D";


### WebserviceITC_Omnitalk  
http://118.67.240.88:5009/Service.asmx


### WebserviceITC_Riddhi  
http://118.67.240.88:5009/Service.asmx


### WebserviceITC_Rivigo  
http://clientapi.rivigo.com/itc/runningvehicles


### WebserviceITC_Trimble  
http://210.210.24.103:8080/SSJS/service/user/json/locationDetails/thirdPartyDataTF?key=KAP5345


### WebserviceLupin_NovireSheetal  
http://webservice.noviretechnologies.com/ws3/rest/controller/services/%20%7Bmethod:%22ref_CurrentStatusDataSendWF%22,username:%22sheetal_user%22,password:%22sheetal7886%22%7D/%7BvehicleNo:%22"+vehicleNoString+"%22%7D";


### WebserviceMD_Fleetox  
http://vtrackgps.com/vehicleLatestPositionService/?apiKey=E59DEC71FC9C8FAFC3C331E9E7329&vehicleId="+vehicleNoString;


### WebserviceMD_Flitrack  
http://track24.in/jsp/Service_v.jsp?user=5781&pass=5781


### WebserviceMD_TMWCosmicagps  
http://cosmicagps.in/external/api/v2/vehicle/sonai/"+vehicleNoString;




