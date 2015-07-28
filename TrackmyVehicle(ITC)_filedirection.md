### For Dashboard:  
1. live_dashboard_N.php (on root directory)  
   It includes main_live_dashboard.php (from src/php/)  
2  live_dashboard_js_css.php (included in main_live_dashboard.php): Useful for **settime **out.  
3. live_dashboard_js.php (include in live_dashboard_js_css.php) : which get information of vehicle via ajax through module_live_vehicles_dashboard.php  
4. get_filtered_xml_text_live_main_dashboard.php is the main php file where dashboard status is set via get_filtered_xml_text_live_dashboard.php and live_location_prev_dashboardN.php  
5. get_filtered_xml_text_live_dashboard.php is used to get xml value of vehicle .  
6. live_location_prev_dashboardN.php is used to set the dashboard status.  


For Dashbord Map
1. live_NMap.php(on root dire)  
2. main_live_NMap.php (inside live_NMap.php) contains:googleMapApiLive_N.php is google map helper  
3.live_js_NMap.php inside live_js_css_NMap.php  