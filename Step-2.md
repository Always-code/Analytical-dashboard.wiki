# Implement REST server

This section explains the implementation of resources for REST API and steps to access REST server on Heroku cloud application. 

### app.py
* This python code is written in Visual Studio Code IDE.
* This code defines 2 resources for REST API.
* In this code, following steps are completed:
> 1. Import _flask, flask_restful, psycopg2, pandas, os, paho.mqtt.client_ python libraries.
> 2. Initialize the demo using flask application
> 3. Define 3 classes of type 'Resource' as follows:
> > * _class All_
> > > Define a list of all resources
> > * _class MachineData_
> > > Select all values from data table in PostgreSQL database. 
> > * _class MachineDataLast_
> > > Select last 200 values from data table in PostgreSQL database.
> 4. Add resources to REST API using _add_resource_ method. For more information on adding resources to API, visit _https://flask-restful.readthedocs.io/en/latest/api.html_

> > **NOTE:** _All_, _MachineData_ and _MachineDataLast_ are class names. You can select class names based on your choice. 

### api.py
* This python code is written in Visual Studio Code IDE.
