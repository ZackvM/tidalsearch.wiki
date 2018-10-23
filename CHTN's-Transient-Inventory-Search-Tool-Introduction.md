## CHTN Transient Inventory Search Application 

**NOTE**:  I actively use this repository not only for repository releases but to keep multiple development environments up-to-date with each other.  Please check back often if you are using this code base!

Cooperative Human Tissue Network (CHTN) is a NCI-sponsored prospective human tissue procurement program. Six separate institutions procure, store and disperse requested human biospecimens to the research community. In addition to investigator directed prospective collection, each institution maintains a transient inventory that is available to researchers. Each institution stores their specimens and annotated data locally. The project goal was to design a transient inventory search tool that accessed multiple disparate databases through a single user interface (web-based and/or mobile platform).  This is the Wiki and git code repository for that project (Tidal Search).  

_**Tidal Search's goals are/were to**_: 
1. Develop a central software to read and display multiple data sources simultaneously giving the appearance of a single datasource.
 - The interface should be simple and easy to use.  Allow for searches of very easy to more complex searches without having to have a in-depth knowledge of CHTN vocabulary or other terms. 
2. Each divisional organization of the CHTN keeps control of their own dataset.  
3. Each divisional organization of the CHTN answers each query request with the data that that division feels is necessary and correct. 
4. properly built webservice are standard within the (computer programming) industry as a method to expose data to the public while protecting the datasource from intrusion. 
5. Since webservices are just webpages that computers read and therefore are accessible over the same infrastructure as other web based entities (http/80,443) no new infrastructure would need to be built. 
6. The webservices are standardized in JSON format therefore the programming language to consume the dataset can be agnostic.  Presently, Tidal Search is written in PHP (The inidividual webservices can be generated in any language the hosting division necessary).    
7. The CHTN user interface takes care of notifying the data progenitor of any requests made of the system.  However, a reverse webservice to write back data to an individual division could have been used instead.
