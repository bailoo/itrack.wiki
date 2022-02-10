#### SAMPLE STRING  
#START:8991541921718097202F:111111111111111:v3.2F:0:2925.9957,N:07658.1999,E:225.5:  0.8:100222:074048.000:14:404,96,582,32ca,-63,-90,404,96,582,32cb,-91,404,96,582,fe0,:   0.00:1297:1:1:1:1:0:0:0:0: 4.16:0:0:0:0:0:0:0:0:0;  

#### Request:    

FullData_PARAM  
imei=111111111111111  
date=2022-02-10  
dtime=Thu Feb 10 07:40:48 UTC 2022  
stime=Thu Feb 10 07:41:04 UTC 2022  
data=START;v3.2F;0;29.43325N;76.96998E;1.48;1297;1;1;1;1;0;0;0;0;4.16;404#96#582#32ca#-63#-90#404#96#582#32cb#-91#404#96#582#fe0#;0;0;0;0;0;0;0;0;0;14;  


LastData_PARAMS  
imei=111111111111111  
stime=Thu Feb 10 07:41:04 UTC 2022  
data=START;v3.2F;0;29.43325N;76.96998E;1.48;2022-02-10 13:10:48;1297;1;1;1;1;0;0;0;0;4.16;1.48;2022-02-10 13:10:48;2022-02-10 13:10:48;404#96#582#32ca#-63#-90#404#96#582#32cb#-91#404#96#582#fe0#;0;0;0;0;0;0;0;0;0;2022-02-10 13:10:48;8991541921718097202F;172.31.62.248;9038;null;null;null;null;14;   

#### Response:  
FullData resp:  
imei: 111111111111111 device time: 2022-02-10 13:00:48 server time: 2022-02-10 13:01:08 a: START b: v3.2F c: 0 d: 29.43325N e: 76.96998E h: null f: 1.48 u: null i: 1297 j: 1 k: 1 m: 1 ci: 404#96#582#32ca#-63#-90#404#96#582#32cb#-91#404#96#582#fe0# mx: 0 my: 0 mz: 0 bx: 0 by: 0 bz: 0 NOS: 14   


LastData resp:    
imei: 111111111111111 stime: 2022-02-10 13:01:08 a: START b: v3.2F c: 0 d: 29.43325N e: 76.96998E f: 1.48 h: 2022-02-10 13:00:48 g: null 
SUPPV:r: 4.16 
s: 1.48 t: 2022-02-10 13:00:48 u: 2022-02-10 13:00:48 
i: 1297 j: 1 ci: 404#96#582#32ca#-63#-90#404#96#582#32cb#-91#404#96#582#fe0# lt: 2022-02-10 13:00:48 Sim: 8991541921718097202F ip: 172.31.62.248 port: 9038 pla: null plo: null pc: null pdt: null   





#### TEST STRING -NORMAL VTS    
NORMAL:661231031744301:v1.35C:1:2312.5630,N:07726.1914,E:507.5:7.408000:111215:132002.000:13::084424.382812:7:7:4:5:9:7:5:5:0:13.784249:0:0:0:0:1:0;  

### ACTUAL STRING -ORISSA  
0=> messageType  
1=> DeviceIMEINo  
2=> IT  
3=> Version  
4=> Fix  

5=> Lat  
6=> Lng  
7=> Altitude  

8=> Speed  
9=> DeviceDate  
10=> DeviceTime  

11=> No_Of_Satellites  
12=> CellName  
13=> distance  

14=> io_value1  
15=> io_value2  
16=> io_value3  
17=> io_value4  
18=> io_value5  
19=> io_value6  
20=> io_value7  
21=> io_value8  
22=> Signal_Strength  
23=> SupplyVoltage  
24=> hdop  
25=> cog  
26=> relay_status  
27=> m1;  
28=> m2;  


#### STORED STRING INDEXES (ORISSA AND OTHERS)  
Actual DataString -Normal     
=========================   
0=> messageType  
1=> DeviceIMEINo  
2=>	Version  
3=>	Fix  

4=>	Lat  
5=>	Lng  
6=>	Altitude  

7=>	Speed  
8=>	DeviceDate  
9=>	DeviceTime  

10=> No_Of_Satellites  
11=> CellName  
12=> distance  

13=> io_value1  
14=> io_value2  
15=> io_value3  
16=> io_value4  
17=> io_value5  
18=> io_value6  
19=> io_value7  
20=> io_value8  
21=> Signal_Strength  
22=> SupplyVoltage  
23=> ax;	hdop (Orissa)  
24=> ay;	cog (Orissa)  
25=> az;	relay_status (Orissa)  
26=> mx;        IT   
27=> my;        0  
28=> mz;  
29=> bx;  
30=> by;  
31=> bz;  


#### HDFC VIBRATION SAMPLE STRING  
NORMAL:865733021569413:3.4ALF:1:2839.9060,N:07705.0606,E:186.9:0.0:040515:110237.000:11:"01B9","68CF":0.00:4000:0:0:0:0:0:4:0:0:3.55:70:19:1044:70:19:1044:0:0;0;  

### SAMPLE_STRING -ITC  
ET215ENSTT;111111;WB1234567891;244;20160202;11:15:33;00002;+21.693715;+078.391256;000.012;000.00;10;1;63950168;12.73;101000;2;0025HASH    

ET215ENSTT;	=> io_header  
111111;	=> io_device_id  
WB1234567891;	=> io_code  
244;	=> io_firmware  
20160202; => io_date  
11:15:33;	=> io_time  
00002;	=> io_cellid  
+21.693715;	=> io_lat  
+078.391256;	=> io_long  
000.012;	=> io_speed  
000.00;	=> io_crs  
10;	=> io_sat  
1;	=> io_gpslock  
63950168;	=> io_distance  
12.73;	=> io_pwrvolt  
101000;	=> io_value1  
2; => io_mode  
0025HASH => io_serial  


Status byte from 33  
--------------------  
NORMAL:		0	MsgType   
359231031744301		1	vserial  
:v1.35C			2	ver  
:1			3	fix  
:2312.5630,N		4	lat  
:07726.1914,E		5	lng  
:507.5			6	alt  
:7.408000		7	speed  
:080211			8	date  
:101842.000		9	time  
:13			10	nofsat  
:			11	cellname  	  
:113024.382812		12	dist  	
:7			13	io1  
:7			14	io2  
:4			15	io3  
:5			16	io4  
:9			17	io5  
:7			18	io6  
:5			19	io7  		
:5			20	io8  
:0			21	sigstr  
:13.784249		22	suppv  
:0			23	sa  
:0			24	gia  
:0			25	goa  
:0			26	sa  
:1			27	ma  
:0;			28	lva  


### GPS PARAMETERS  
VEHICLE TRACKING  

Full Data Parameters:  

a = Message Type  
b = Version  	
c = Fix  
d = Latitude	 
e = Longitude  	
f = Speed  	
g = Server Time	  
h = Device Time	  
i to p = IO’s (configurable)  	
q = Signal Strength  	 
r = Supply Voltage  
ci= Cell ID  
ax = Acceleration -X Axis  
ay= Acceleration -Y Axis  
az= Acceleration -Z Axis  
mx= Maximum Acceleration -X Axis  
my= Maximum Acceleration -Y Axis  
mz= Maximum Acceleration -Z Axis  
bx= Maximum Braking -X Axis  
by= Maximum Braking -Y Axis  
bz= Maximum Braking -Z Axis  

Last Data Parameters:  

a = Message Type  	
b = Version	  
c = Fix	  
d = Latitude  	
e = Longitude	  
f = Speed	  
g = Server Time	  
h = Device Time	  
i to p = IO’s (configurable)	  
q = Signal Strength  	
r = Supply Voltage  	
s = Day Max Speed  	
t = Day Max Speed Time	  
u = Last Halt Time  
ci= Cell ID  
ax = Acceleration -X Axis  
ay= Acceleration -Y Axis  
az= Acceleration -Z Axis  
mx= Maximum Acceleration -X Axis  
my= Maximum Acceleration -Y Axis  
mz= Maximum Acceleration -Z Axis  
bx= Maximum Braking -X Axis  
by= Maximum Braking -Y Axis  
bz= Maximum Braking -Z Axis  

PERSON TRACKING  
(NOTE: In this case data is not coming from VTS devices but from mobile application)  

Full Data Parameters  

a = Message Type	  
b= Version  	
c =Fix	  
d = Latitude	  
e = Longitude	  
f = Speed (NA)	  
g = Server Time	  
h = Device Time	  
ab = cell id  

Last Seen Parameters:  

a = Message Type  
b= Version	 
c =Fix	  
d = Latitude	  
e = Longitude	  
f = Speed (NA)	  
g = Server Time	  
h = Device Time	  
ab = cell id  

### FULL DATA STRING  
String imei = "1234567";  
String dtime = "2015-12-07 11:45:18";  
String fullData = "N;v1.45C;1;46.25148;39.86157;0.06;2;5;3;5;6;6;3;5;0;12.88;abcd;1;0;0;1;0;0;1;0;0";  

### LAST DATA STRING  
String lastSeenData = "N;v1.45C;1;26.25858;79.82557;0.06;2015-01-22@00:00:09;2;5;3;5;6;6;3;5;0;12.88;21;13:09:10;20:20:20;abcd;1;0;0;1;0;0;1;0;0";  


###  BLACK BOX PARAMETERS  
Header<T.0.1>:			ODT.0.1:  
IMEI,				860998022317550  
Sys_mode,			2  
No.ofBackup,		        1	  
UTC_time,                       080248.000  
UTC Date,		        26122012   
GPS_signal,			105	  
Lat,				N1714.3666  
Long,				E07828.4209  
Altitude,			618.2	  
Speed,				000  
Distance,			35.0	  
GSM signal,			31  
IO's				0111100  
internal Battery,	        010	  	
Vcc,				11.8  
ADC lvl				002.0  
Fuel Rod data,		        0000  
Working hour Value,	        920	  	
Sim CCID;			0  