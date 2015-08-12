IP: 54.175.45.115  

#INSTALLATION

Put ~/.bashrc

export VISUAL=vi

sudo apt-get install php5    
sudo apt-get install php5-mysql php5-gd  
sudo apt-get install mysql-client  
sudo apt-get install php5-curl  


##Change TimeZone

sudo rm /etc/localtime

sudo ln -s /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
