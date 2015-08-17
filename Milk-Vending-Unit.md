## Database Table Required  for data logged from telnet.  
Database table name must be in p-ruler because project in cakephp and its policy to detect p-ruler nomenclature  




(1.) FillingUnitRegulars (**on Casanadra**)  
  
|SL	|FIELD_NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE                 |  
|-------|:-------------:|:-------------:|:-----:|:-------------:|:----------------------:|  
|0	|sno	        |Int(15)	|No	|Primary key  	|                        |
|1	|msgType	|Varchar(20)	|No	|a	        |COMM                    | 
|2	|version	|Varchar(10)	|YES	|b	        |V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N|  
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E|  
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss|  
|6	|deviceDatetime	|datetime	|NO	|h	|-Do-  |
|7      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|
|8	|milkQty	|Varchar(11)	|YES	|i	|-1.5  |
|9	|temperature	|Varchar(11)	|YES	|t	|24.5  |
|10	|regularTime	|Datetime	|YES	|j	|yyyy-mm-dd hh:mm:ss|  
|11	|milkDensitie	|Varchar(11)	|YES	|f	|1.030|  
|12	|coinRate	|Varchar(11)	|YES	|cr	|0.0|    
|13	|rfidRate	|Varchar(11)	|YES	|rr	|0   | 
|14	|milkRate	|Varchar(11)	|YES	|rr	|34  |
|15	|despensingHold	|Varchar(1)	|YES	|dh	|1   |  
|16	|acVoltage	|Varchar(11)	|YES	|ac	|-0.01  |  
|17	|dcVoltage	|Varchar(11)	|YES	|dc	|10.7  |  
|18	|chemicalLevel	|Varchar(11)	|YES	|cl	|3   |  
|19	|chemicalQty	|Varchar(11)	|YES	|cq	|3.9  | 



(2.) FillingUnitAlarms (**on mysql**)   

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE            |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-----------------:|  
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM  |  
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  | 
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss  |
|6	|deviceDatetime	|datetime	|NO	|h	|-Do-  |
|7      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|
|8	|alarmType	|Varchar(2)	|NO	|m	|0 or 1 or 2 or 3 or 4 or 5 or 6  |
|9      |milkqty	|Varchar(11)    |YES    |i      |29.2  |
|10	|authOpen	|Varchar(1)	|YES	|p	|0 or 1 or blank  |
|11	|alarmRemarks	|Varchar(50)	|YES	|n	|29.2 qty or 208.09 specified  |
|12	|chemicalLevel	|Varchar(11)	|YES	|cl	|3   |
|13	|chemicalQty	|Varchar(11)	|YES	|cq	|3.9  |

Above table is common for low milk(0),cip_hold(6),door_open(1),door_close(2),milk_filling(3) ,adultration(4),adultration2(5)  



(3.) FillingUnitMilkFillings (**on mysql**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE        |  
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:|
|0	|sno	|int(15)	|NO	|Primary key | 	
|1	|msgType	|Varchar(20)	|NO	|a	|COMM | 
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss  |
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss  |
|7      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|
|8	|authOpen	|Varchar(1)	|YES	|p	|0    | 
|9	|doorOpenTime	|datetime	|YES	|y	|yyyy-mm-dd hh:mm:ss | 
|10	|doorCloseTime	|datetime	|YES	|z	|yyyy-mm-dd hh:mm:ss | 
|11	|initialMilkQty	|Varchar(11)	|YES	|r	|-0.48|  
|12	|finalMilkQty	|Varchar(11)	|YES	|s	|-2.41  |
|13	|initialMilkTime	|datetime	|YES	|k	|        
|14	|finalMilkTime	|datetime	|YES	|l	|    |       
|15	|specifiedMilkQty	|Varchar(11)	|YES	|t	|208.0  |
|16	|milkDensity	|Varchar(11)	|YES	|f	|1.030|  
|17	|chemicalLevel	|Varchar(11)	|YES	|cl	|3  |
|18	|chemicalQty	|Varchar(11)	|YES	|cq	|8.76  |



(4.) FillingUnitAdultrations (**in mysql**)  


|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  |
|1	|msgType	|Varchar(20)	|NO	|a	|COMM | 
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss|  
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss | 
|7      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|
|8	|doorOpenFlag	|Varchar(1)	|YES	|o	|1 | 
|9	|authOpen	|Varchar(1)	|YES	|p	|1 | 
|10	|doorOpenTime	|datetime	|YES	|y	|yyyy-mm-dd hh:mm:ss|  
|11	|doorCloseTime	|datetime	|YES	|z	|yyyy-mm-dd hh:mm:ss|  
|12	|initialMilkQty	|Varchar(11)	|YES	|r	|-2.41|  
|13	|finalMilkQty	|Varchar(11)	|YES	|s	|66  |
|14	|initialMilkTime	|datetime	|YES	|k	|yyyy-mm-dd hh:mm:ss | 
|15	|finalMilkTime	|datetime	|YES	|l	|yyyy-mm-dd hh:mm:ss | 
|16	|milkGapStartTime	|datetime	|YES	|u	|yyyy-mm-dd hh:mm:ss | 
|17	|milkGapStopTime	|datetime	|YES	|v	|yyyy-mm-dd hh:mm:ss  |
|18	|adultrationType	|Varchar(11)	|NO	|at	|4 or 5  |

   Adultration type 4= for adultration less than 5 liter
   Adultration type=5  for adultration is more than 5  and above liter  


(5.) FillingUnitCipCleanings (**in mysql**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE  | 
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM  |
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss  |
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss  |
|7      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|
|8	|cipType	|Varchar(1)	|NO	|o	|1  |





(6.) DispensingUnits (**in casandra**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE      |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM | 
|2	|version	|Varchar(10)	|YES	|b	|V1.8 | 
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N | 
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E|  
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss | 
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss | 
|7      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|
|8	|milkQty	|Varchar(11)	|YES	|i	|11.09|  
|9	|milkAmtPaid	|Varchar(11)	|YES	|j	|222 | 
|10	|modeRequestType	|Varchar(11)	|YES	|o	|Cash or coin or rfid | 
|11	|milkDensity	|Varchar(11)	|YES	|f	|1.07 | 
|12	|status	|Varchar(1)	|YES	st	|1 | 
|13	|milkRate	|Varchar(11)	|YES	|mr	|23.98 |   

(7.) ModeUnits (**in casandra**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE  |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM  |
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss|  
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss|  
|7      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|
|8	|milkQty	|Varchar(11)	|YES	|i	|11.09|  
|9	|milkAmtPaid	|Varchar(11)	|YES	|j	|222  |  
|10	|cardId	|Varchar(40)	|YES	|p	|ppppppppppppppppppppppppppp or blank | 
|11	|modeType	|Varchar(20)	|NO	|mt	|Card or cash or coin|  

This common table  for coin_unit,rfid_unit,remote_unit  

(8.) ErrorLogs (**in casandra**)  


|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE  |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|1	|sno	|Int(15)	|NO	|Primary key	|  
|2	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss | 
|3	|dataLog	|Varchar(300)	|YES	|er	|Long string  |
|4      |imei           |varchar(20)    |NO     |x      |xxxxxxxxxxxxxxx|





The above all tables are required to save data from telnet. More tables of accounts related is not published here .This will be published later  


