**Information concerning the server setup for the CHTN Transient Inventory Website**

A server was provisioned within the DigitalOcean NY Datacenter Network.  After the provisioning the following steps were taken to configure the LAMP (Linux-Apache-MySQL-PHP) server for the Transient Inventory application.

1. Sub-Domain Setup (one for Development site/One for Production site [Other sub-domains could be added, if required]) 
  - These steps are for Ubuntu/Apache 
  - Make directory structure under /var/www (as subdomain_name/public_html, i.e:  /var/www/dev.chtn.science/public_html) 
  - Change Ownership of directorys to the appache user (usually www-data:www-data) 
  - Make holder Files (index.php) within the public_html directory
  - Create virtual host files by copying /etc/apache2/sites-available/000-default.conf to subdomain name

  `cp /etc/apache2/sites-available/000-default.conf dev.chtn.science.conf`  

  - The contents of the file conf file should be as follows: 
       - serveradmin #email address#
       - servername #domain name#
       - serveralias #subdomain name#
       - documentroot #path to subdomain documents#
  
  - Enable Apache Redirects (Redirect ALL traffic at the index.php file in the public_html).  Redirects go in /etc/apache2/apache2.conf ... if access to the server root configuration file is not available, the the redirects can be placed in the .htaccess (if that option is enabled) in the document root directory. 

  - Enable Subdomains 
    
    `a2ensite dev.chtn.science.conf`

  - Disable default site 
  
    `a2dissite 000-default.conf`

  - Restart apache2

    `service apache2 restart`

  - create application directory structure for the ZSPF (Zack Simplified PHP Framework).  [For this iteration of the application, I have created the directory directly off the root file system.  This path will be referenced in the PHP index.php file]

      +--- /srv

      +--- /srv/tidal

      +--- /srv/tidal/dataconn

      +--- /srv/tidal/devdataconn

      +--- /srv/tidal/webapp

      +--- /srv/tidal/webapp/appsupport

      +--- /srv/tidal/webapp/builders

      +--- /srv/tidal/webapp/dataservices

      +--- /srv/tidal/webapp/dataservices/posters

      +--- /srv/tidal/webapp/dataservices/getters

      +--- /srv/tidal/webapp/developmentnotes

      +--- /srv/tidal/webapp/extlib

      +--- /srv/tidal/webapp/objects

      +--- /srv/tidal/webapp/objects/icons
 
      +--- /srv/tidal/devapp
   
      +--- /srv/tidal/devapp/appsupport

      +--- /srv/tidal/devapp/builders

      +--- /srv/tidal/devapp/dataservices

      +--- /srv/tidal/devapp/dataservices/posters

      +--- /srv/tidal/devapp/dataservices/getters

      +--- /srv/tidal/devapp/developmentnotes

      +--- /srv/tidal/devapp/extlib

      +--- /srv/tidal/devapp/objects

      +--- /srv/tidal/devapp/objects/icons

2.  Setup MySQL database
  - Change root password (run mysql_secure_installation - if installed on server)
  - Create account for application to use (register it in the dataconn folders).  Grant SELECT/UPDATE/INSERT only - except on the Key Table - allow Delete on THIS table only. 

3.  Create appropriate CNAME and A records in DNS services 

4. Enable SSL
  -  run the certbot (if installed on the image).  certbot is for the letsencrypt SSL certificate.  Follow instructions and redirect ALL traffic at port 443 and the HTTPS

5. Upload PHP code from repository

    
  


