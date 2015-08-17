## Database Table Required  for data logged from telnet.  
Database table name must be in p-ruler because project in cakephp and its policy to detect p-ruler nomenclature  




(1.) ### filling_unit_regulars  (**on Casanadra**)  
  
|SL	|FIELD_NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE                 |  
|-------|:-------------:|:-------------:|:-----:|:-------------:|:----------------------:|  
|0	|sno	        |Int(15)	|No	|Primary key  	|                        |
|1	|msgType	|Varchar(20)	|No	|a	        |COMM                    | 
|2	|version	|Varchar(10)	|YES	|b	        |V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N|  
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E|  
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss|  
|6	|deviceDatetime	|datetime	|NO	|h	|-Do-  |
|7	|milkQty	|Varchar(11)	|YES	|i	|-1.5  |
|8	|temperature	|Varchar(11)	|YES	|t	|24.5  |
|9	|regularTime	|Datetime	|YES	|j	|yyyy-mm-dd hh:mm:ss|  
|10	|milkDensitie	|Varchar(11)	|YES	|f	|1.030|  
|11	|coinRate	|Varchar(11)	|YES	|cr	|0.0|    
|12	|rfidRate	|Varchar(11)	|YES	|rr	|0   | 
|13	|milkRate	|Varchar(11)	|YES	|rr	|34  |
|14	|despensingHold	|Varchar(1)	|YES	|dh	|1   |  
|15	|acVoltage	|Varchar(11)	|YES	|ac	|-0.01  |  
|16	|dcVoltage	|Varchar(11)	|YES	|dc	|10.7  |  
|17	|chemicalLevel	|Varchar(11)	|YES	|cl	|3   |  
|18	|chemicalQty	|Varchar(11)	|YES	|cq	|3.9  | 



(2.) ### filling_unit_alarms (**on mysql**)   

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE            |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-----------------:|  
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM  |  
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  | 
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss  |
|6	|deviceDatetime	|datetime	|NO	|h	|-Do-  |
|7	|alarmType	|Varchar(2)	|NO	|m	|0 or 1 or 2 or 3 or 4 or 5 or 6  |
|8	|alarmRemarks	|Varchar(50)	|YES	|n	|29.2 qty or 208.09 specified  |
|9	|chemicalLevel	|rchar(11)	|YES	|cl	|3   |
|10	|chemicalQty	|Varchar(11)	|YES	|cq	|3.9  |

Above table is common for low milk(0),cip_hold(6),door_open(1),door_close(2),milk_filling(3) ,adultration(4),adultration2(5)  

(3.) ### filling_unit_values (**on mysql**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE              |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------------:|  
|0	|sno	|Int(15)	|NO	|Primary key|	  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM  | 
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |  
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N | 
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E | 
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss|  
|6	|deviceDatetime	|datetime	|NO	|h	|-Do-  |
|7	|alarmType	|Varchar(2)	|NO	|m	|0 or 1 or 2 or 3 or 4 or 5 or 6 | 
|8	|milkqty	|Varchar(11)	|YES	|i	|29.2  |
|9	|authOpen	|Varchar(1)	|YES	|p	|0 or 1 or blank  |
|10	|chemicalLevel	|Varchar(11)	|YES	|cl	|3  |
|11	|chemicalQty	|Varchar(11)	|YES	|cq	|3.9 | 

Above table is common for low milk(0),cip_hold(6),door_open(1),door_close(2), milk_filling(3),adultration(4),adultration2(5)  


(4.) ### filling_unit_milk_fillings (**on mysql**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE        |  
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:|
|0	|sno	|int(15)	|NO	|Primary key | 	
|1	|msgType	|Varchar(20)	|NO	|a	|COMM | 
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss  
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss  
|7	|authOpen	|Varchar(1)	|YES	|p	|0    | 
|8	|doorOpenTime	|datetime	|YES	|y	|yyyy-mm-dd hh:mm:ss | 
|9	|doorCloseTime	|datetime	|YES	|z	|yyyy-mm-dd hh:mm:ss | 
|10	|initialMilkQty	|Varchar(11)	|YES	|r	|-0.48|  
|11	|finalMilkQty	|Varchar(11)	|YES	|s	|-2.41  |
|12	|initialMilkTime	|datetime	|YES	|k	|        
|13	|finalMilkTime	|datetime	|YES	|l	|    |       
|14	|specifiedMilkQty	|Varchar(11)	|YES	|t	|208.0  |
|15	|milkDensity	|Varchar(11)	|YES	|f	|1.030|  
|16	|chemicalLevel	|Varchar(11)	|YES	|cl	|3  |
|17	|chemicalQty	|Varchar(11)	|YES	|cq	|8.76  |



(5.) ### filling_unit_adultrations(**in mysql**)  


|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  |
|1	|msgType	|Varchar(20)	|NO	|a	|COMM | 
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss|  
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss | 
|7	|doorOpenFlag	|Varchar(1)	|YES	|o	|1 | 
|8	|authOpen	|Varchar(1)	|YES	|p	|1 | 
|9	|doorOpenTime	|datetime	|YES	|y	|yyyy-mm-dd hh:mm:ss|  
|10	|doorCloseTime	|datetime	|YES	|z	|yyyy-mm-dd hh:mm:ss|  
|11	|initialMilkQty	|Varchar(11)	|YES	|r	|-2.41|  
|12	|finalMilkQty	|Varchar(11)	|YES	|s	|66  |
|13	|initialMilkTime	|datetime	|YES	|k	|yyyy-mm-dd hh:mm:ss | 
|14	|finalMilkTime	|datetime	|YES	|l	|yyyy-mm-dd hh:mm:ss | 
|15	|milkGapStartTime	|datetime	|YES	|u	|yyyy-mm-dd hh:mm:ss | 
|16	|milkGapStopTime	|datetime	|YES	|v	|yyyy-mm-dd hh:mm:ss  |
|17	|adultrationType	|Varchar(11)	|NO	|at	|4 or 5  |

   Adultration type 4= for adultration less than 5 liter
   Adultration type=5  for adultration is more than 5  and above liter  


(6.) ### filling_unit_cip_cleaning(**in mysql**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE  | 
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM  |
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss  |
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss  |
|7	|cipType	|Varchar(1)	|NO	|o	|1  |





(7.) ### dispensing_unit(**in casandra**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE      |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM | 
|2	|version	|Varchar(10)	|YES	|b	|V1.8 | 
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N | 
|4	|lng	|Varchar(30)	|YES	|e	|72.92502E|  
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss | 
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss | 
|7	|milkQty	|Varchar(11)	|YES	|i	|11.09|  
|8	|milkAmtPaid	|Varchar(11)	|YES	|j	|222 | 
|9	|modeRequestType	|Varchar(11)	|YES	|o	|Cash or coin or rfid | 
|10	|milkDensity	|Varchar(11)	|YES	|f	|1.07 | 
|11	|status	|Varchar(1)	|YES	st	|1 | 
|12	|milkRate	|Varchar(11)	|YES	|mr	|23.98 |   

(8.) ### mode_unit(**in casandra**)  

|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE  |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|0	|sno	|Int(15)	|NO	|Primary key	|  
|1	|msgType	|Varchar(20)	|NO	|a	|COMM  |
|2	|version	|Varchar(10)	|YES	|b	|V1.8  |
|3	|lat	|Varchar(30)	|YES	|d	|19.05466N  |
|4	lng	|Varchar(30)	|YES	|e	|72.92502E  |
|5	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss|  
|6	|deviceDatetime	|datetime	|NO	|h	|yyyy-mm-dd hh:mm:ss|  
|7	|milkQty	|Varchar(11)	|YES	|i	|11.09|  
|8	|milkAmtPaid	|Varchar(11)	|YES	|j	|222  |  
|9	|cardId	|Varchar(40)	|YES	|P	|Xxxxxxxxxxxxxx or blank | 
|10	|modeType	|Varchar(20)	|NO	|Mt	|Card or cash or coin|  

This common table  for coin_unit,rfid_unit,remote_unit  

(9.) ### error_log (**in casandra**)  


|SL	|FIELD _NAME	|DATA_TYPE	|NULL	|ABREVIATION	|EXAMPLE  |
|-------|:-------------:|:-------------:|:-----:|:-------------:|:-------------:| 
|1	|sno	|Int(15)	|NO	|Primary key	|  
|2	|serverDatetime	|datetime	|NO	|g	|yyyy-mm-dd hh:mm:ss | 
|3	|dataLog	|Varchar(300)	|YES	|er	|Long string  |





The above all tables are required to save data from telnet. More tables of accounts related is not published here .This will be published later  


