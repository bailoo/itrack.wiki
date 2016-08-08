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

**Pluer Naming in cake PHP of above database table:  **

'TransporterMappingNM','Account','AccountDetail','MyTransporter','EmailLog','TenderRequestNM','SiteRegistrationTransporterNM','SiteRegistrationCustomerNM','BiddingInfoNM','TenderResultNM' 

**# REST API for Mobile is developed in Cake PHP 2.8, with the follwing documentation.**  

**Table Name and Usage:**  
1. tender_request_nm : This table for publishing tender with its line number , line number may be multiple for one tender. For example:  

|sno|  tender_id    |  line_id |
|---|:-------------:|---------:|
| 1 |  1            | 1        |
| 2 |  1            |   2      |
| 3 |  2            |    3     |










 

