# Directory Structure for the Code

+--- /srv [Can be placed anywhere as long as it is referenced in the index.php]

+--- /srv/tidal [application folder]

+--- /srv/tidal/dataconn [Connections and credentials to various datasources - In Production]

+--- /srv/tidal/devdataconn [Connections and credentials to various datasources - In Development]

+--- /srv/tidal/webapp [Application PHP files - Production site]

+--- /srv/tidal/webapp/appsupport [PHP general functions - across all applications not just TI]

+--- /srv/tidal/webapp/builders [PHP files to generate object content]

+--- /srv/tidal/webapp/dataservices [PHP files to read/write webservices as datasources]

+--- /srv/tidal/webapp/dataservices/posters [POSTing Methods]

+--- /srv/tidal/webapp/dataservices/getters [GETting Methods]

+--- /srv/tidal/webapp/developmentnotes [Development Notes - This is just a scratch pad directory]

+--- /srv/tidal/webapp/extlib [External library files]

+--- /srv/tidal/webapp/objects [Public Physical files - Must be gotten through the appsupport.base64File function]

+--- /srv/tidal/webapp/objects/icons [Physical files - see above]

+--- /srv/tidal/devapp [DEVELOPMENT FILE STRUCTURE REPLICATES PRODUCTION - See explanation above]

+--- /srv/tidal/devapp/appsupport

+--- /srv/tidal/devapp/builders

+--- /srv/tidal/devapp/dataservices

+--- /srv/tidal/devapp/dataservices/posters

+--- /srv/tidal/devapp/dataservices/getters

+--- /srv/tidal/devapp/developmentnotes

+--- /srv/tidal/devapp/extlib

+--- /srv/tidal/devapp/objects

+--- /srv/tidal/devapp/objects/icons