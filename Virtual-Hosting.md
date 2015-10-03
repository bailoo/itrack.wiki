vim /etc/apache2/sites-available  

a2ensite  
service apache2 reload  

sudo a2enmod rewrite
sudo service apache2 restart
