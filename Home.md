Welcome to the wiki of this repository!

This wiki contains the instructions that allow you to deploy the "Jogo" projects on your machine.

##Introduction
This repository reflects the source code of the four products created from the software product line evolution scenario that we introduce in a paper called "Traceability Mechanism for Evolving Software Product Lines" ins ESEM2016 Conference.

##Preparing the environment
1 The projects were coded using Eclipse. So make sure that you have Eclipse IDE installed on your device.
2 The projects are Web-based projects. Therefore you have to install Apache Server on your device.
3 The projects are connected to a database created on MySQL. Install MySQL on your device.

##Deployment steps
1 Download the projects from the Code tab.
2 Configure the connection to the database. A Java file within the projects is called "DbConnection.java" in which we create a connection from the project to the MySQL database. We used the following parameters: 
- Database schema: jogo_v001
- Username: root
- Password: mysql
You can use the similar parameters, or you can update the "DbConnection.java" with your own parameters.
3 Creating the database on MySQL (you can use MySQL Workbench). 
- Open MySQL and login
- Create a new schema. We called the schema that we created "jogo_v001". You can call it anything you want, but make sure to update it in the "DbConnection.java".
- Set the schema as the default schema.
- Run the following script to create the table:
CREATE TABLE `tbl_match` (
  `mat_id` bigint(20) NOT NULL AUTO_INCREMENT,
  `mat_homeTeam` varchar(100) NOT NULL,
  `mat_awayTeam` varchar(100) NOT NULL,
  `mat_homeScore` int(11) DEFAULT NULL,
  `mat_awayScore` int(11) DEFAULT NULL,
  PRIMARY KEY (`mat_id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8;
- Finally, feel free to add some data to the table, or keep it empty.
4 Import the projects to Eclipse IDE, configure the Apache Server and set the Apache Server as a runtime in the Project facets (right-click on the project to find it).
