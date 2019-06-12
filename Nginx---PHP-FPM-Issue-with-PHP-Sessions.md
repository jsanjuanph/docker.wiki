If you're experiencing issues with sessions when using Nginx + PHP-FPM:

* check the user/group which is used to run the PHP-FPM process in the configuration file.  In the CentOS 6.10 package install from EPEL, the configuration file to check is in /etc/php-fpm.d/www.conf.

`user = nginx`
`group = nginx`

* check the path where the session is saved.  In the CentOS 6.10 PHP-FPM install, the directory /var/lib/php/session does not exist, so you have to manually create this and then change the permission to whatever is the user/group the PHP-FPM process is configured to run as.

`php_value[session.save_path] = /var/lib/php/session`




