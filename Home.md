# Welcome to the MARSFarm-web_VX wiki!

Version X is a prototype of future development.
This is a place to document the design and issues.
## Purpose

This site's function is to display charts of environment and plant data, on task and aggregate levels;
as well as a data input site for setting up organizations, experiments and tasks.
This site keeps a clear separation between the Raspberry Pi firmware on the MARSFarm box, the MongoDB database, and this software.
All communication between the box and this software is through the database.
## Software
This is a web application written in Python using Flask and Blueprint.
Future version of the MARSFarm server software
This project explores creating a web server using Python, Flask, Blueprints and MongoDB.
## Data
The data design has been [previously documented](https://github.com/webbhm/DataModeling/wiki), and will not be duplicated here.
This is basically a combination of Business Process Modeling (BPM) and a Data Warehouse. BPM treats everything as an activity, collecting who, what, when and where information.  The data warehouse aspect means that the records are populated with derived data that makes queries faster and easier.
## Workflows - how the user should interact with the application
* [Login](https://github.com/webbhm/MARSFarm-web_VX/wiki/Login_Workflow)
* [Create Experiment](https://github.com/webbhm/MARSFarm-web_VX/wiki/Experiment_Workflow)
* [Create Trial](https://github.com/webbhm/MARSFarm-web_VX/wiki/Trial_Workflow)
* [Create Recipe](https://github.com/webbhm/MARSFarm-web_VX/wiki/Recipe_Workflow)
* [Create Plant List](https://github.com/webbhm/MARSFarm-web_VX/wiki/Plant_Workflow)
* [Create Trial](https://github.com/webbhm/MARSFarm-web_VX/wiki/Login_Workflow)

