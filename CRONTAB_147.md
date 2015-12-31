#0,10 * * * * sh /var/www/html/vts/weather_risk_beta/src/php/itc_trigger_mail/send_nod_alert.sh > /dev/null 2>&1
0,10 * * * * sh /var/www/html/vts/weather_risk_beta/src/php/itc_route_deviation_alert/send_deviation_alert.sh > /dev/null 2>&1
#0,30 * * * * sh /var/www/html/vts/weather_risk_beta/src/php/itc_auto_snooz/snooz_restore.sh  > /dev/null 2>&1
*/15 * * * * sh /home/VTS/GPRSLoggerLocal/alert_DD30.sh > /dev/null 2>&1
#*/2 * * * * sh /var/www/html/vts/beta/src/php/send_last_data_log_alert.sh /dev/null 2>&1
#*/10 * * * * sh /home/VTS/GPRSLogger1/restart_rts_person.sh > /dev/null 2>&1
45 21 * * * sh /home/VTS/GPRSLoggerLocal/restart_rts_app.sh > /dev/null 2>&1
#00 16 * * * sh /home/VTS/GPRSLoggerLocal/restart_rts_app.sh > /dev/null 2>&1
##57 15 * * * sh /home/UNIX_SORTING/sort_script_static.sh > "/home/UNIX_SORTING/vts_sorting_log/$(date +%Y-%m-%d_%H:%M).log" > /dev/null 2>&1
#10 01 * * * sh /home/UNIX_SORTING/sort_script_static.sh > /home/UNIX_SORTING/vts_sorting_log/2014-01-16.log
10 01 * * * sh /home/UNIX_SORTING/sort_script_static.sh > /home/UNIX_SORTING/vts_sorting_log/log_2014.log
10 22 * * * sh /home/UNIX_SORTING/make_tar.sh > /dev/null 2>&1
10 03 * * * sh /home/UNIX_SORTING/ResortScript/data_migration.sh > /dev/null 2>&1
10 12 * * * sh /home/UNIX_SORTING/ResortScript/resort_script.sh > /dev/null 2>&1
#26 13 * * * sh /home/UNIX_SORTING/test1.sh > /home/UNIX_SORTING/vts_sorting_log/2013-12-09.log >/dev/null 2 >&1
#*/30 * * * * sh /home/VTS/GPRSLogger1/restart_rts_app.sh > /dev/null 2>&1
#*/30 * * * * sh /home/VTS/gps_report/gps_report_action_cron.sh > /dev/null 2>&1  
##0,50 * * * * sh /home/VTS/gps_report/gps_report_action_cron.sh > /dev/null 2>&1  
#00 01 * * * sh /home/XMLTransferCode/v1.11/sort_xml_cron.sh /dev/null 2>&1  
#* * * * * sh /home/VTS/iespl_sms_sender/alert_module_cron.sh > /dev/null 2>&1  
* * * * * sh /home/VTS/iespl_sms_sender/iespl_sms_sender_cron.sh > /dev/null 2>&1  
####### TMP DATA MIGRATION  
#56 19 * * * sh /home/UNIX_SORTING/ResortScript/data_migration.sh > /dev/null 2>&1  
#20 23 * * * sh /home/UNIX_SORTING/ResortScript/resort_script.sh > /dev/null 2>&1  

###### ITC -147  
#0,5 * * * * sh /home/VTS/iespl_sms_sender/iespl_sms_sender_itc_cron.sh > /dev/null 2>&1  
0,50 * * * * sh /var/www/html/vts/beta/src/php/rsplTest.sh  > /dev/null 2>&1  
##############  
50 21 * * * sh /home/VTS/GPRSLoggerLocal/reset_nd_session.sh > /dev/null 2>&1  
0,10 * * * * sh /hourly_report_ln/out_of_fleet_itc/send_10min_alert.sh > /dev/null 2>&1  
