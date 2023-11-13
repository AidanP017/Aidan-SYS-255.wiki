**Objectives**

* Install a constant management software of your choice on blog01 (https://www.dokuwiki.org/install:ubuntu).
* * Update and upgrade Ubuntu using the following command:
* * * _sudo apt-get update && sudo apt-get upgrade_
* * Install Apache2 and PHP using the following command:
* * * _sudo apt-get install apache2 libapache2-mod-php php-xml_
* * Restart Apache2 using the following command:
* * * _systemctl restart apache2_
* * Enable the Apache Rewrite module using the following command:
* * * _sudo a2enmod rewrite_
* * Navigate to the /var/www directory using the following command:
* * * _cd /var/www_
* * Download the latest stable release of Dokuwiki using the following command:
* * * _sudo wget https://download.dokuwiki.org/src/dokuwiki/dokuwiki-stable.tgz_
* * Uncompress the package using the following command:
* * * _sudo tar xvf dokuwiki-stable.tgz_
* * Move the package to this location using the following command:
* * * _sudo mv dokuwiki-*/ dokuwiki_
* * Change the permissions of this directory using the following command:
* * * _sudo chown -R www-data:www-data /var/www/dokuwiki_
* * Change the document root in Apache to point to /var/www/dokuwiki using one of the following commands:
* * * _sudo vim /etc/apache2/sites-enabled/000*.conf_
* * * _sudo nano /etc/apache2/sites-enabled/000*.conf_
* * * * Replace "DocumentRoot /var/www/html" with "DocumentRoot /var/www/dokuwiki"
* * Change the AllowOverrides setting in Apache2 to use .htaccess files for security using one of the following commands:
* * * _sudo vim /etc/apache2/apache2.conf_
* * * _sudo nano /etc/apache2/apache2.conf_
* * * * Under the directory /var/www/, replace "AllowOverride None" with "AllowOverride All"
* * Restart the Apache2 service using the following command:
* * * _sudo service apache2 restart_
* * Open up a browser and visit http://IP-address-of-your-server/install.php to initially configure your Dokuwiki server.
* * * Establish a server name, superuser name, password, and the type of wiki that it will be recognized as.
* * Delete the install.php file after finishing configuring Dokuwiki using the following command:
* * * _sudo rm /var/www/dokuwiki/install.php_
__________________________________________________________________________________
* Configure hosts, IP addresses, and other network information accordingly with an IP under .11.
__________________________________________________________________________________
* Join blog01 to the AD domain.
__________________________________________________________________________________
* Install the HTTP server.
__________________________________________________________________________________
* Perform a blog with the AD account.