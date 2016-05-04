### RAW MILK 
1.Color coding is done in header as required.  
2.All differences are in minutes now.  
					
3.Manual Close Time = If invoice is closed manually in previous date between -12 AM to 11:59 PM   	

4.Server Close Time = It is system time. If invoice is closed by Server then only Server Time will be displayed. But in   case Server close is not done and invoice is closed manually then Server Close Time will be same as Manual Close Time   otherwise.  

5.Est unload time = It is displayed in report as it is which is added from portal.  

6. Difference in Close Time (Minutes) = It is now Plant HaltTime - Unload Estimate Time (X-V).  

7. Transportation Age is =  Plant in time - GPRS Dispatch Time  
8. Final Milk age =   
Earlier it was -  $milk_age+ ($close_time - $dispatch_time)  
Now it is - Transportation Age + Estimate Unload Time + Difference in Close Time  

9. Delay in arrival = PlanInTime(R&S) - TargetTime(AB)  

10. Invoice pick cases : As discussed regarding time conditions, giving you the detail here.   
All invoices are taken which satisfies below conditions -   

A. If invoice Create DateTime is between : [(minus) -7th day 12 AM] AND [Current Datetime] AND [Invoice is Open].  
B. If invoice Edited between : [(minus) -3 day 12 AM] AND [Current Datetime] AND invoice open.  
C. If invoice Edited between : [(minus) -1 day 12 AM] AND [Current Datetime] AND [irrespective of invoice open/close]  
