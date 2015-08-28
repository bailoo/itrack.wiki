### RESTART CRON  
sudo service cron restart  


COMMAND -
========
crontab -e  
no crontab for ubuntu - using an empty one  

Select an editor.  To change later, run 'select-editor'.  
  1. /bin/ed  
  2. /bin/nano        <---- easiest  
  3. /usr/bin/vim.basic  
  4. /usr/bin/vim.tiny  

Choose 1-4 [2] -  

ENTRIES -  
5 * * * * /mnt/itrack/ReportPhpBackend/hourly_report/mumbai/send_hourly_mail_halt.sh  >> $HOME/ml.log 2>&1  
#39 * * * * /mnt/itrack/ReportPhpBackend/hourly_report/mumbai/test_mail.sh  >> $HOME/ml.log 2>&1  
1 * * * * /mnt/itrack/ReportPhpBackend/hourly_report/nagpur/send_hourly_mail_halt.sh  >> $HOME/ml.log 2>&1  
2 * * * * /mnt/itrack/ReportPhpBackend/hourly_report/delhi/send_hourly_mail_halt.sh  >> $HOME/ml.log 2>&1  
#* * * * * /mnt/itrack/ReportPhpBackend/hourly_report/delhi/test_mail.sh  >> $HOME/ml.log 2>&1  
