# REST API  
## **Base URL to Hit**  
http://54.175.239.41/rest_app_ride_share. IP Address later may be changed to domain or other IP  

## 1. SignUp  
  Url to hit: 
baseurl/rest_manages/signUp.json  

_Required Parameters_:   

**CaseA: if self Signup  **

'LoginId = 'taseen12';  
'LoginType' = '3';  
'UniqueId' = '';  
'Password' = 'taseen';  
'Name'= 'Abdus Salam Taseen';  
'GeoCoord' = '26.49623461286439, 80.25294899940491';  
'PhoneNo' = '7668832636';  
'Email' = 'taseen@iembsys.com';  
'GCMRegistrationID'='fcAcYJ1TFeE:APA91bGif1aYZwDnusY7z5Hx2j8JOwgBxMY9YxqPFy27AxOud4f4eO-rWh5ug78U4gw2wzuLLVDSUFUu3XKpyuOb19gHwCts1mV_YRljTXTAoMDqk7zeALWFvrvSSFSL7XcX1wsgThuf';  

****CaseB: Signup via Gmail**:**  
'LoginId = 'taseen12';  
'LoginType' = '1';  
'UniqueId' = '';  
'Password' = 'taseen';  
'Name'= 'Abdus Salam Taseen';  
'GeoCoord' = '26.49623461286439, 80.25294899940491';  
'PhoneNo' = '7668832636';  
'Email' = 'taseen@iembsys.com';  
'GCMRegistrationID'='fcAcYJ1TFeE:APA91bGif1aYZwDnusY7z5Hx2j8JOwgBxMY9YxqPFy27AxOud4f4eO-rWh5ug78U4gw2wzuLLVDSUFUu3XKpyuOb19gHwCts1mV_YRljTXTAoMDqk7zeALWFvrvSSFSL7XcX1wsgThuf';  

## 2. LoginVerify  
When successfull signup.The OTP is generated to there respective mobile no. This Api need to verify when user is newly created.  
 Url to hit: 
baseurl/rest_logins/loginVerify.json  

_Required Parameters_:  


'LoginId'= 'taseen10';  
'LoginType' = '3';             
'AccountID' = 'aWVzcGxAdWJ1bnR1XzE0';  
'VerificationCode' = 'WvUE';  
'GCMRegistrationID'='fcAcYJ1TFeE:APA91bGif1aYZwDnusY7z5Hx2j8JOwgBxMY9YxqPFy27AxOud4f4eO-rWh5ug78U4gw2wzuLLVDSUFUu3XKpyuOb19gHwCts1mV_YRljTXTAoMDqk7zeALWFvrvSSFSL7XcX1wsgThuf';


## 3. Login  

baseurl/rest_logins/login.json  

_Required Parameters_:  

'LoginId' = 'taseen';  
'LoginType'= '3';  
'UniqueId' = '';  
'Password'= 'qwe';  
'GCMRegistrationID'='fcAcYJ1TFeE:APA91bGif1aYZwDnusY7z5Hx2j8JOwgBxMY9YxqPFy27AxOud4f4eO-rWh5ug78U4gw2wzuLLVDSUFUu3XKpyuOb19gHwCts1mV_YRljTXTAoMDqk7zeALWFvrvSSFSL7XcX1wsgThuf';  

            
  
## 4. ForgetPassword 

baseurl/rest_logins/loginPasswordForget.json  

_Required Parameters_:  
             
'LoginId' = 'taseen10';  
'LoginType' = '3';             
'Email' = 'taseen@iembsys.com';  

## 5. UserPreference  

baseurl/rest_manages/userPreference.json  

_Required Parameters_:  

'AccountID' = 'aWVzcGxAdWJ1bnR1XzEz';  
'Sex' = '2'; //1=>male,0=>female,2=>all  
'AgeLessThan30'= '1'; //1=>yes, 0=>no  
'AgeGreaterThanEqual30' = '1'; //1=>yes,0=>no  
'Remarks' = 'test';  
'Smoking' = '1';  
'Alcoholic'= '1';  

## 6. NearBy User  

baseurl/rest_mains/nearByUser.json   

_Required Parameters_:  
'AccountID'= 'aWVzcGxAdWJ1bnR1XzI=';  
'Radius' = ''; //in km //default is 5 km   
'DataLimit' ='';//default is 50 user data,   
'NextDataLimit' =''; //when 1 it required datalimt value  


## 7. Profile Editing  

baseurl/rest_manages/myProfile.json  

_Required Parameters_:  
'AccountID' = 'aWVzcGxAdWJ1bnR1XzI=';  
'LoginType'='3';  
'ProfileType' = 'geocoord';   
 if('ProfileType'=='photo')  
 {                  $data['Photo']='iVBORw0KGgoAAAANSUhEUgAAAMgAAAAoCAYAAAC7HLUcAAADtUlEQVR4Xu2aLZYqMRCFMxuAFaARg8WwAnaABQEWgwUBFoMFARaDRqAxWBBoVgAbmPcu7/Q7PX3SP0k16TTcnDNqOpXKrXykKsmXUurn7x+bvQJf9l3Z03cFEFwCIosSAZHp53VvAiIPDwGRa+itBQIiDw0BkWvorQUCIg8NAZFr6K0FAiIPDQGRa+itBQIiDw0BkWvorQUCIg8NAZFr6K0FAiIPDQGRa+itBTEg7XZb1Wo11Wg0VKVS+T/Rx+Ohzuezut1uar/feyVAp9NR8Dvaer2ejZ8ExEa1kvSxBgQLbDQaPeFIa4BkPp97AQr8XiwWWpfr9XraVHT/JyA2qpWkjxUg+AWeTqfGU5xMJmq73Rr3y6vD9/e32mw2v3a6sG0CkpfS72PHGBAsst1uZ60A0pjj8Wjd37Yj0j/AAf/jGgGxVfd9+xkDgp0DO0i0oeZYLpfqcrk8F+FgMND+UqMeGQ6HzhVdr9eq1WoljktAnIfF+wGNATmdTtqFH02fsBixKHUgNZtNp8LEQR11goA4DUspBjMCJC69wu6hW/TX6zXPYthKUF29BH/DJ26BYQJiJfFbdzICJFAinKoAGiy4aPGN063D4VDoDqIDGr7iRE13yEBA3nqtW03OCpAsI+EoVXfX4KoGAaA4TIjezXS7XVWtVrXpHwHJEtnP+uYlgCTl/C5OseJOrII6Ka4+IiCftfizzDZXQLAwcXmoO+WCM652D93uhbRqtVo9NSEgWZYGv4ECuQGClAYLM+6eAce/SG9QA7yy9fv9J6ThhvoIu0e4htKdsHEHeWVkymk7F0BQa8xms9gbalwM4u7j1XDoTqx0YHIHKediLcJrMSC6X+zwRJDWIL1x0XR3NBj/fr//Gh67nS4NDPzUncol+M+3WC6CW9AYIkCSinEssvF47PSBYty9i6m22PEMXvYSEFOBS/S9NSBJcLhKqaI6E5ASrbySuGoFSFJaFS2IXepAQFyq/RljGQOS9po3y0td5PoonvNuBCRvRWnPGJAsr2LTZH3VZWHaa93AL0AePQrG/4K6A0W9AcCsQdICXuL/GwES977KdP6vAiSrHzzmzaoUvzMCJO1IN6ucBCSrUvyuaAWMAIl7gGg6CQJiqhi/L0oBI0CKctLzcVmDeB4giXsERKLev74ERK6htxYIiDw0BESuobcWCIg8NARErqG3FgiIPDQERK6htxYIiDw0BESuobcWCIg8NARErqG3FgiIPDQERK6htxYIiDw0BESuobcW/gDZOWY4lzJl1QAAAABJRU5ErkJggg==';
   }              
  else if('ProfileType'=='name')  
 {  
   'Name'='Abdus Salam Taseen';                  
 }  
 else if('ProfileType'=='age')  
 {               
    'Age'='33';               
 }  
 else if('ProfileType'=='sex')  
 {                
    'Sex'='Male';               
}  
 else if('ProfileType'=='address')   
 {               
    'Address'='G-710,AV-1';                
 }   
 else if('ProfileType'=='geocoord')  
 {                
   'GeoCoord'='26.4969266,80.2298568';  
 }  
 //critical  
 else if('ProfileType'=='phone')  
 {  
      'PhoneNo'='7668832658';  
      'OldPhoneNo'='7668832658';  
 }  
else if('ProfileType'=='phoneconfirm')  
{  
    'OTP'='12er';           
}  
else if('ProfileType'=='email')  
{  
     'Email'='';  
     'OldEmail'='';  
}  
else if('ProfileType']=='emailconfirm')  
 {  
   'VerificationCode'='dfdf';  
                
 }  
else if('ProfileType'=='emailconfirm')  
{  
 'OTP'='12er';          
}  
else if('ProfileType'=='password')  
{  
    'Password'='';  
    'OldPassword'='';  
}  

## 8. My Vehicle
  Url to hit: 
baseurl/rest_manages/myVehicle.json  

_Required Parameters_:  

'AccountID' = 'aWVzcGxAdWJ1bnR1XzE=';  
'VehicleRegNo' = '60';            
'ActionType' = 'new';  
'ActionType'=='edit')  
 {
       //$data['Parameter']='manufacturerName';  
                //$data['ManufacturerName']='Honda4';  
              'Parameter'='image';     
                'Image'='iVBORw0KGgoAAAANSUhEUgAAAMgAAAAoCAYAAAC7HLUcAAADtUlEQVR4Xu2aLZYqMRCFMxuAFaARg8WwAnaABQEWgwUBFoMFARaDRqAxWBBoVgAbmPcu7/Q7PX3SP0k16TTcnDNqOpXKrXykKsmXUurn7x+bvQJf9l3Z03cFEFwCIosSAZHp53VvAiIPDwGRa+itBQIiDw0BkWvorQUCIg8NAZFr6K0FAiIPDQGRa+itBQIiDw0BkWvorQUCIg8NAZFr6K0FAiIPDQGRa+itBTEg7XZb1Wo11Wg0VKVS+T/Rx+Ohzuezut1uar/feyVAp9NR8Dvaer2ejZ8ExEa1kvSxBgQLbDQaPeFIa4BkPp97AQr8XiwWWpfr9XraVHT/JyA2qpWkjxUg+AWeTqfGU5xMJmq73Rr3y6vD9/e32mw2v3a6sG0CkpfS72PHGBAsst1uZ60A0pjj8Wjd37Yj0j/AAf/jGgGxVfd9+xkDgp0DO0i0oeZYLpfqcrk8F+FgMND+UqMeGQ6HzhVdr9eq1WoljktAnIfF+wGNATmdTtqFH02fsBixKHUgNZtNp8LEQR11goA4DUspBjMCJC69wu6hW/TX6zXPYthKUF29BH/DJ26BYQJiJfFbdzICJFAinKoAGiy4aPGN063D4VDoDqIDGr7iRE13yEBA3nqtW03OCpAsI+EoVXfX4KoGAaA4TIjezXS7XVWtVrXpHwHJEtnP+uYlgCTl/C5OseJOrII6Ka4+IiCftfizzDZXQLAwcXmoO+WCM652D93uhbRqtVo9NSEgWZYGv4ECuQGClAYLM+6eAce/SG9QA7yy9fv9J6ThhvoIu0e4htKdsHEHeWVkymk7F0BQa8xms9gbalwM4u7j1XDoTqx0YHIHKediLcJrMSC6X+zwRJDWIL1x0XR3NBj/fr//Gh67nS4NDPzUncol+M+3WC6CW9AYIkCSinEssvF47PSBYty9i6m22PEMXvYSEFOBS/S9NSBJcLhKqaI6E5ASrbySuGoFSFJaFS2IXepAQFyq/RljGQOS9po3y0td5PoonvNuBCRvRWnPGJAsr2LTZH3VZWHaa93AL0AePQrG/4K6A0W9AcCsQdICXuL/GwES977KdP6vAiSrHzzmzaoUvzMCJO1IN6ucBCSrUvyuaAWMAIl7gGg6CQJiqhi/L0oBI0CKctLzcVmDeB4giXsERKLev74ERK6htxYIiDw0BESuobcWCIg8NARErqG3FgiIPDQERK6htxYIiDw0BESuobcWCIg8NARErqG3FgiIPDQERK6htxYIiDw0BESuobcW/gDZOWY4lzJl1QAAAABJRU5ErkJggg==';  
               'SNo'=3;  
            }  
            else if('ActionType'=='new')  
            {  
                'ManufacturerName' ='Honda';  
                'Model' ='civic';  
                'VehicleType' ='';  
              'FuelType' ='Petrol';  
                'Seater'='4';  
               'AirConditioner'='1';  
                'Image'='iVBORw0KGgoAAAANSUhEUgAAAMgAAAAoCAYAAAC7HLUcAAADtUlEQVR4Xu2aLZYqMRCFMxuAFaARg8WwAnaABQEWgwUBFoMFARaDRqAxWBBoVgAbmPcu7/Q7PX3SP0k16TTcnDNqOpXKrXykKsmXUurn7x+bvQJf9l3Z03cFEFwCIosSAZHp53VvAiIPDwGRa+itBQIiDw0BkWvorQUCIg8NAZFr6K0FAiIPDQGRa+itBQIiDw0BkWvorQUCIg8NAZFr6K0FAiIPDQGRa+itBTEg7XZb1Wo11Wg0VKVS+T/Rx+Ohzuezut1uar/feyVAp9NR8Dvaer2ejZ8ExEa1kvSxBgQLbDQaPeFIa4BkPp97AQr8XiwWWpfr9XraVHT/JyA2qpWkjxUg+AWeTqfGU5xMJmq73Rr3y6vD9/e32mw2v3a6sG0CkpfS72PHGBAsst1uZ60A0pjj8Wjd37Yj0j/AAf/jGgGxVfd9+xkDgp0DO0i0oeZYLpfqcrk8F+FgMND+UqMeGQ6HzhVdr9eq1WoljktAnIfF+wGNATmdTtqFH02fsBixKHUgNZtNp8LEQR11goA4DUspBjMCJC69wu6hW/TX6zXPYthKUF29BH/DJ26BYQJiJfFbdzICJFAinKoAGiy4aPGN063D4VDoDqIDGr7iRE13yEBA3nqtW03OCpAsI+EoVXfX4KoGAaA4TIjezXS7XVWtVrXpHwHJEtnP+uYlgCTl/C5OseJOrII6Ka4+IiCftfizzDZXQLAwcXmoO+WCM652D93uhbRqtVo9NSEgWZYGv4ECuQGClAYLM+6eAce/SG9QA7yy9fv9J6ThhvoIu0e4htKdsHEHeWVkymk7F0BQa8xms9gbalwM4u7j1XDoTqx0YHIHKediLcJrMSC6X+zwRJDWIL1x0XR3NBj/fr//Gh67nS4NDPzUncol+M+3WC6CW9AYIkCSinEssvF47PSBYty9i6m22PEMXvYSEFOBS/S9NSBJcLhKqaI6E5ASrbySuGoFSFJaFS2IXepAQFyq/RljGQOS9po3y0td5PoonvNuBCRvRWnPGJAsr2LTZH3VZWHaa93AL0AePQrG/4K6A0W9AcCsQdICXuL/GwES977KdP6vAiSrHzzmzaoUvzMCJO1IN6ucBCSrUvyuaAWMAIl7gGg6CQJiqhi/L0oBI0CKctLzcVmDeB4giXsERKLev74ERK6htxYIiDw0BESuobcWCIg8NARErqG3FgiIPDQERK6htxYIiDw0BESuobcWCIg8NARErqG3FgiIPDQERK6htxYIiDw0BESuobcW/gDZOWY4lzJl1QAAAABJRU5ErkJggg==';  
               'PurchaseYear'='2010';  
            }  
            else if('ActionType'=='delete')  
            {  
                'SNo'=11;  
            }  
            else if('ActionType'=='list')  
            {  
                //--  
            }  

## 9. My Route 

baseurl/rest_manages/myRoute.json   
  
_Parameter  _  

'AccountID' = 'aWVzcGxAdWJ1bnR1XzE=';                       
'ActionType' = 'editall';  
 if('ActionType'=='edit')
 {
       'Parameter'='startLocName';
       'StartLocName'='Rizwan';
       'SNo'=1;
 }
 if($data['ActionType']=='editall')
            {
                $data['SNo']=1;
                $data['RouteName'] = 'SayedNagar-Rizwan';
                $data['StartLocName']='RizwanHome';
                $data['StartLocCoord']='26.476659,80.2714001';
                $data['EndLocName']='OfficeWR';
                $data['EndLocCoord']='26.4954104,80.2498801';
                $data['ViaRoute']='';
                $data['ViaCoord']='';
                $data['OnwardTime']='09:45:00';
                $data['ReturnTime']='07:01:00';
                $data['Days']='1:1:1:1:1:1:0';
                $data['Remarks']='2nd Sat Not';
            }
            else if($data['ActionType']=='new')
            {
                $data['RouteName'] = 'SayedNagar-PankiRoad';
                $data['StartLocName']='RizwanHome';
                $data['StartLocCoord']='26.476659,80.2714001';
                $data['EndLocName']='OfficeWR';
                $data['EndLocCoord']='26.4954104,80.2498801';
                $data['ViaRoute']='';
                $data['ViaCoord']='';
                $data['OnwardTime']='09:45:00';
                $data['ReturnTime']='07:01:00';
                $data['Days']='1:1:1:1:1:1:0';
                $data['Remarks']='2nd Sat Not';
            }
            else if($data['ActionType']=='delete')
            {
                $data['SNo']=1;
            }
            else if($data['ActionType']=='list')
            {
                //--
            }

## 10. My Route 

baseurl/rest_manages/myRoute.json   
  
_Parameter  _ 

 $data['AccountID'] = 'aWVzcGxAdWJ1bnR1XzE=';                       
            $data['ActionType'] = 'editall';
            if($data['ActionType']=='edit')
            {
                $data['Parameter']='startLocName';
                $data['StartLocName']='Rizwan';
                $data['SNo']=1;
            }
            if($data['ActionType']=='editall')
            {
                $data['SNo']=1;
                $data['RouteName'] = 'SayedNagar-Rizwan';
                $data['StartLocName']='RizwanHome';
                $data['StartLocCoord']='26.476659,80.2714001';
                $data['EndLocName']='OfficeWR';
                $data['EndLocCoord']='26.4954104,80.2498801';
                $data['ViaRoute']='';
                $data['ViaCoord']='';
                $data['OnwardTime']='09:45:00';
                $data['ReturnTime']='07:01:00';
                $data['Days']='1:1:1:1:1:1:0';
                $data['Remarks']='2nd Sat Not';
            }
            else if($data['ActionType']=='new')
            {
                $data['RouteName'] = 'SayedNagar-PankiRoad';
                $data['StartLocName']='RizwanHome';
                $data['StartLocCoord']='26.476659,80.2714001';
                $data['EndLocName']='OfficeWR';
                $data['EndLocCoord']='26.4954104,80.2498801';
                $data['ViaRoute']='';
                $data['ViaCoord']='';
                $data['OnwardTime']='09:45:00';
                $data['ReturnTime']='07:01:00';
                $data['Days']='1:1:1:1:1:1:0';
                $data['Remarks']='2nd Sat Not';
            }
            else if($data['ActionType']=='delete')
            {
                $data['SNo']=1;
            }
            else if($data['ActionType']=='list')
            {
                //--
            }
              

## 10. Group 

baseurl/rest_manages/groupUser.json   
  
_Parameter  _ 

$data['AccountID'] = 'aWVzcGxAdWJ1bnR1XzE=';                       
            $data['ActionType'] = 'request';
            if($data['ActionType']=='request')
            {
                $data['GroupMemberAccountID']='aWVzcGxAdWJ1bnR1XzM=';             
            }
            else if($data['ActionType']=='reject')
            {
                $data['GroupParentAccountID']='aWVzcGxAdWJ1bnR1XzEz='; 
            }
            else if($data['ActionType']=='accept')
            {
                $data['GroupParentAccountID']='aWVzcGxAdWJ1bnR1XzE0'; 
            }
            else if($data['ActionType']=='leave')
            {
                $data['GroupParentAccountID']='aWVzcGxAdWJ1bnR1XzE0'; 
            }           
            else if($data['ActionType']=='block')
            {
                $data['GroupParentAccountID']='aWVzcGxAdWJ1bnR1XzE0'; 
            }
            else if($data['ActionType']=='unblock')
            {
                $data['GroupParentAccountID']='aWVzcGxAdWJ1bnR1XzE0'; 
            }  



## 11. chatReceiver

baseurl/rest_mains/chatReceiver.json  
  
_Parameter  _ 

$data['ActionType'] = 'chatone';
            if($data['ActionType']=='chatrequest')
            {
                $data['SelfAccountID'] = 'aWVzcGxAdWJ1bnR1XzY=';
                $data['ToAccountID'] = 'aWVzcGxAdWJ1bnR1XzI=';
                //return to mobile
                //SelfAccountID='123',SelfGCMRegistrationID='3333cdfdfee',ToAccountID='124',ToGCMRegistrationID='yhhhh778hh',status=1
                              
            }
            else if($data['ActionType']=='chatone')
            {
                $data['SelfAccountID'] = 'aWVzcGxAdWJ1bnR1XzY=';
                $data['SelfGCMRegistrationID'] = 'csLzsugv3-k:APA91bE83G1duy6GAJdZb75djI8KreS7BzUHhUGMea59A4hdU7UUglcZPkYzur7_xCTvIMOHAabYJ_3wV8VbY7LSBnEK90iJrVXqcaGLWjgT2zNjgGvgTUIut3zmoos2YrZXvc1VtM4Z';
                $data['SelfMobile'] = '84239714419';
                $data['SelfName'] = 'dolly chauhan';
                $data['ToAccountID'] = 'aWVzcGxAdWJ1bnR1XzI=';
                $data['ToGCMRegistrationID'] = 'eyPsVlN81GY:APA91bHRboTErrPNZTFYDOcOyFpfNqY6H2c6HAmOYm9uxh5oU-bKMAZLCNt3i4SLQYhbi1ofFj5Qgn9MJ6iGbJaKcSY9xKazURbwBXJCabZSzsn_1DfLNO5i9Rb8USpC-EoKDyki9Ie2';
                $data['Message']='hello user'; 
                
                //return to mobile via gcm
                 //AccountID='123',SelfGCMRegistrationID='3333cdfdfee',ToAccountID='124',ToGCMRegistrationID='yhhhh778hh',status=1,message='xyz'
                
            }  
                


## 12. viewProfile  

baseurl/rest_manages/viewProfile.json  
  
_Parameter  _   

'AccountID' = 'aWVzcGxAdWJ1bnR1XzI=';  
 -----------------------------------------------------
