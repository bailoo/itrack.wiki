### INSTALL NGNIX WEB SERVER IN UBUNTU  
https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/?_bt=573371260709&_bk=&_bm=&_bn=g&_bg=134448916520&gclid=Cj0KCQiA0p2QBhDvARIsAACSOOOhnBiDV87qDZ_eLwhjcXxD0xHTEYGbiKgdkBhDb6-E4K8m7fd6EpIaAhkeEALw_wcB  

### GET UBUNTU VERSION   
lsb_release -a  


### Install Apache2  
sudo apt-get update  
sudo apt-get upgrade  
sudo apt-get install apache2  
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/mynewsite.conf  
Enable :  
sudo a2ensite mynewsite  
sudo a2enmod rewrite  
sudo service apache2 restart  
Disable :  
sudo a2dissite mynewsite  
sudo service apache2 restart  

sudo apt-get install libapache2-mod-auth-mysql  
Enable Auth:  
sudo a2enmod auth_mysql  
sudo service apache2 restart  
Disable Auth:  
sudo a2dismod auth_mysql  
sudo service apache2 restart  

HTTPS Conf  
sudo a2enmod ssl  
sudo a2ensite default-ssl    
sudo service apache2 restart   

### Install java 7     
sudo add-apt-repository ppa:webupd8team/java    
sudo apt-get update    
sudo apt-get install oracle-java7-installer  

### Install java 8  
$ sudo add-apt-repository ppa:webupd8team/java    
$ sudo apt-get update   
$ sudo apt-get install oracle-java8-installer    


sudo apt-get install htop  

Put given line in ~/.bashrc  

export VISUAL=vi  
Run below command on shell  
source ~/.bashrc  

IF needed : timezone in UTC and is not set  
sudo dpkg-reconfigure tzdata  
vim ~/.bashrc  
export TZ=UTC  
source ~/.bashrc  


sudo apt-get install php5    
sudo apt-get install php5-mysql php5-gd    

### INSTALL MYSQL   
The program 'mysql' can be found in the following packages:  
 * mysql-client-core-5.5  
 * mariadb-client-core-5.5  
 * mysql-client-core-5.6  
 * percona-xtradb-cluster-client-5.5  
Try: sudo apt-get install <selected package>  

### REMOVE MYSQL COMPLETELY   
sudo apt-get purge mysql-server mysql-client mysql-common mysql-server-core-5.5 mysql-client-core-5.5  
sudo rm -rf /etc/mysql /var/lib/mysql  
sudo apt-get autoremove  
sudo apt-get autoclean  
  
sudo apt-get install mysql-client  
sudo apt-get install mysql-server    
sudo apt-get install php5-curl    

Change TimeZone :  
sudo rm /etc/localtime  

sudo ln -s /usr/share/zoneinfo/Asia/Kolkata /etc/localtime  

### Install GIT    
sudo apt-get update  
sudo apt-get install git  

Copy Library from other server -  
sudo scp -i key -r mail_api ubuntu@52.6.227.60:/mnt/upload/  
sudo scp -i key -r mail_api ubuntu@52.6.227.60:/mnt/upload/  


Remove lock file : unfinished installation  
sudo rm /var/lib/apt/lists/lock  
sudo rm /var/cache/apt/archives/lock  
ps aux | grep apt  
kill -9 processnumber  

### INSTALL PYTHON  
sudo apt-get install build-essential checkinstall  
sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev  
sudo add-apt-repository ppa:fkrull/deadsnakes  
sudo apt-get update  
sudo apt-get install python2.7  
