#m4.xlarge EC2

Instance does not have any ephemeral storage




1. Install Oracle Java

2. Install PHP5, MySQL Server, Apache2

3. Enable apache rewrite module

4. Configure apache virtual host

5. Configure time zone IST

6. Apache logging

  Edit /etc/logrotate.d/apache2

  size 100M

  rotate 2

  Edit /etc/apache2/apache2.conf

  LogLevel crit

sudo service apache restart