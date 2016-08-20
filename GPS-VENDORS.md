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








