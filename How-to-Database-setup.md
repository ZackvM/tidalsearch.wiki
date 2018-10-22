# Database Setup Scripts (v0.0.3)
/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;
DROP TABLE IF EXISTS `sys_ekeys`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `sys_ekeys` (
  `ekeyid` int(11) NOT NULL AUTO_INCREMENT,
  `sessionkey` varchar(500) DEFAULT NULL,
  `esecret` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`ekeyid`)
) ENGINE=InnoDB AUTO_INCREMENT=247 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;
DROP TABLE IF EXISTS `sys_registeredservices`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `sys_registeredservices` (
  `serviceid` int(11) NOT NULL AUTO_INCREMENT,
  `identifiercode` varchar(45) DEFAULT NULL,
  `servicename` varchar(45) DEFAULT NULL,
  `activeInd` int(1) DEFAULT NULL,
  `requesttype` varchar(45) DEFAULT NULL,
  `endpoint` varchar(1000) DEFAULT NULL,
  `headerspecificjson` longtext,
  `credentialuser` varchar(9999) DEFAULT NULL,
  `credentialpassword` varchar(9999) DEFAULT NULL,
  `authencode` varchar(500) DEFAULT NULL,
  `documentationURL` varchar(1500) DEFAULT NULL,
  `samplebody` longtext,
  `curlexample` longtext,
  PRIMARY KEY (`serviceid`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;
DROP TABLE IF EXISTS `sys_webrequests`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `sys_webrequests` (
  `requestid` int(11) NOT NULL AUTO_INCREMENT,
  `sessioncode` varchar(500) DEFAULT NULL,
  `city` varchar(500) DEFAULT NULL,
  `region` varchar(500) DEFAULT NULL,
  `country` varchar(500) DEFAULT NULL,
  `postalcode` varchar(500) DEFAULT NULL,
  `ip` varchar(500) DEFAULT NULL,
  `organization` varchar(500) DEFAULT NULL,
  `device` varchar(45) DEFAULT NULL,
  `requested` varchar(2000) DEFAULT NULL,
  `onwhen` datetime DEFAULT NULL,
  PRIMARY KEY (`requestid`)
) ENGINE=InnoDB AUTO_INCREMENT=597 DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;
DROP TABLE IF EXISTS `tbl_searchrequests`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `tbl_searchrequests` (
  `requestid` varchar(150) NOT NULL,
  `sessionid` varchar(150) DEFAULT NULL,
  `onwhen` datetime DEFAULT NULL,
  `searchJSON` longtext,
  PRIMARY KEY (`requestid`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;
 