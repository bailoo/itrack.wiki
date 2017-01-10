### 1.Web Application server  
IP: 52.3.186.189  
Process : Main VTS - www.itracksolution.com  

### 2.Analytics server       
IP: 54.209.239.51  
www.itrackanalytics.co.in  
(OLD analytics-obsolete : 52.6.227.60)  

### 1. Analytics server-2  
IP: 54.84.134.95   


Processes : ITC web services, php motherdairy reports  

### 3.Listener server-1  
IP1: 52.20.25.249   
Domain : www.itrackrtd.com  
Processes: ALL VTS listeners  
Listener types -   
A).AWSDataListener1_normal  (8001,8002,8003,8004,8005,8006,8007,8008,8009,8010)      
B).AWSDataListener2_okResp  (9001,9002,9003,9004,9005,9006,9007,9008,9009,9010)    
C).AWSDataListener3_nauitcalMiles  (8012,8013,8014,8015)      
D).AWSDataListener4_10011_person (1011)       
E).AWSDataListener5_Hdfc_OkResp8011 (8011)     
F).AWSDataListener6_BlackBox (7001)  

### 4.Listener server-2  
IP2 : 54.172.73.252   
Domain : www.itrackrtd2.co.in  
Processes: ALL VTS and ITC listeners + ITC DD30  
AWSDataListener_Etrans (6000,6001,6003,6004,6005,6006)  

### 5.HDFC Server  
IP: 54.172.21.127  
Processes :   
ITC web : www.trackmyvehicle.co.in  
ITC background services -dfg,fs,rr  
hdfc_beta : www.gaaditracker.com  
spm  
ecodrivesolution.co.in  


### 6.Go4 server -Obsolete 
IP: 111.118.182.147  
Processes : www.itracksolution.co.in  
www.tracemyvehicle.co.in  


### 7.Test Server  
IP : 54.175.239.41  
www.nimbumirchee.co.in  
rest_nimbu_mirchee  
rest_api rideshare 
CUGL  

### 8.Local server  
IP: 1.22.173.190  
Processes: webservices: ride share  
webservices: my_transporter  

### 9. CCE SERVER  
IP : 52.90.92.92  
DOMAIN : ingencce.com  

### 10. WEATHER FORECASTING SERVER  
IP : 54.174.222.143  
  
  
  
  

### 11. LISTENER RESTART SCRIPTS

Server : LISTENER-1  
IP : 52.20.25.249  

/mnt/jarRunnableBackend/jarPortListerner/AWSDataListener/restart_listener.sh  
logout  

Server : LISTENER-2  
IP : 54.172.73.252  
/mnt/jarRunnableBackend/jarPortListerner/AWSDataListener/restart_listener.sh  
logout  


Server : ANALYTICS  
IP : 52.6.227.60  
/mnt/jarRunnableBackend/jarWebservicePull/restart_listener.sh  
logout  


### PHILIPS Account (Server : LISTENER-2, IP : 54.172.73.252)   
/mnt/jarRunnableBackend/jarPortListerner/AWSDataListener  
AWS_data_alert_phillips.jar  &  

It is already running and entry in done in restart listener.sh in LISTINER-2. If needed can be killed and restarted.  
