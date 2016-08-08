# API for Android Applications  

**Database Table**:    
transporter_mapping_nm  
account  
account_detail  
my_transporters  
email_log  
tender_request_nm  
site_registration_transporter_nm  
site_registration_customer_nm  
bidding_info_nm  
tender_result_nm 
material_info_nm  
 

**Pluer Naming in cake PHP of above database table:  **

'TransporterMappingNM','Account','AccountDetail','MyTransporter','EmailLog','TenderRequestNM','SiteRegistrationTransporterNM','SiteRegistrationCustomerNM','BiddingInfoNM','TenderResultNM','MaterialInfoNM'  

**# REST API for Mobile is developed in Cake PHP 2.8, with the following documentation.**  

**Table Name and Usage:**  
1. **tender_request_nm** : 
(a). This table for publishing tender with its line number , line number may be multiple for one tender. For example:  

|sno|  tender_id    |  line_id |
|---|:-------------:|---------:|
| 1 |  1            | 1        |
| 2 |  1            |   2      |
| 3 |  2            |    3     |  

(b). from_site_id, to_site_id : it may be comma separated multiple id as foreign key of site_registration_customer_nm  . But site id value will reflect to its value.  

condition: 1.  if partial bid and multiple site_id may or may not assigned to transporter but atleast 1 site id for transportation (from-to) matched then we allowed to view tender and bid partially to that site which is assigend.
In case of API we send site_name with its 0 / 1 flag value to identify the transporter apps that this site is not assigned to you.So in apps if mistaken check the siteid then it not allowed to submit.  

(c). **Vehicle_capacity**:  Tender provider provide vehicle capacity according to its need 9 tone,15tn,1109 etc  


(d). **Tender_type**: onetime /rolling :  if onetime then transporter not able to see whether she is a least bidder while in rolling bidder able to watch if she is a least bidder or not.  

(e).** Partial_bid_allowed**: if value 1 then allowed else if value is 0 then not allowed.  

(f). **Open_close_tender**: if value is 1 then it is open to all transporter and if 0 then it is inside the boundary of customer's transporter  

**# Rest API for call live tender:**

**# Table :customer_tender_feature_nm:** //
Feature_id  1,2,3  
default_name  site_id_wise,partial_bid,tender_open  
feature_enabled  1,1,1  
customer_id  2083,2083,2083  
-----------------------Not clear for feature----------------------  


 

