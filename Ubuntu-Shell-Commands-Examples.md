### GIT help  
git help -a

### SCP source to destination server (with Password)     
scp -r vts_2015_07_29.tar.gz root@122.15.24.182:/media/IESPL_BCKP1/    

### SCP source to destination server (with Key)     
scp -i VTSKey.pem -r vts_2015_07_29.tar.gz root@122.15.24.182:/media/IESPL_BCKP1/    

### Alternate copy command  
rsync -avz source root@ip:/    

### FIND LARGEST DIRECTORY IN TREE
du -a | sort -rn | head

du -ah | sort -hr | head			//HUMAN READABLE


### INSTALL SCP  
yum -y install openssh-clients  

## EX: OUTPUT MYSQL QUERY TO CSV    
SELECT lorry_no,vehicle_no,tanker_type,email,mobile,qty_kg,fat_percentage,snf_percentage,fat_kg,create_id,create_date, edit_id,edit_date,unload_accept_time,close_time,system_time from invoice_mdrm where close_time ='0000-00-00 00:00:00' order by sno desc INTO OUTFILE 'rawmilk_closed_invoices.csv' FIELDS TERMINATED BY ',' ENCLOSED BY '"' LINES TERMINATED BY '\n';  

### Enable byobu  
byobu -enable

### Disable byobu
dbyobu -disable