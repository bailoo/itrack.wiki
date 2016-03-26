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





