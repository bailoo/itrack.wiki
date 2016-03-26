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

## 8. Profile Editing  

baseurl/rest_manages/myProfile.json         

