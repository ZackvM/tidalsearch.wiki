**Information concerning the server setup for the CHTN Transient Inventory Website**

A server was provisioned within the DigitalOcean NY Datacenter Network.  After the provisioning the following steps were taken to configure the LAMP (Linux-Apache-MySQL-PHP) server for the Transient Inventory application.

1. Sub-Domain Setup (one for Development site/One for Production site [Other sub-domains could be added, if required]) 
  - These steps are for Ubuntu/Apache 
  - Make directory structure under /var/www (as subdomain_name/public_html, i.e:  /var/www/dev.chtn.science/public_html) 
  - Change Ownership of directorys to the appache user (usually www-data:www-data) 
  - Make holder Files (index.php) within the public_html directory
  - Create virtual host files by copying /etc/apache2/sites-available/000-default.conf to subdomain name
  `cp /etc/apache2/sites-available/000-default.conf dev.chtn.science.conf`  