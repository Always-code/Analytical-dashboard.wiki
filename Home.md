# Overview

This document explains the python code required to build and run the analytical dashboard in python. This document also explains the layout and user-interactive elements in the analytical dashboard. To build and run the dashboard refer to the user guide provided with this demo.

This demo uses Visual Studio Code **Integrated Development Environment (IDE)**. This demo contains 6 python files. Each python file is a python code that accomplishes a specific function, explained as follows:
* sensorDataHandler.py creates a data table in PostgreSQL database. 
* publisher.py reads temperature, pressure, humidity, roll, pitch and yaw values from Raspberry Pi-4 controller.
* subscriber.py collects temperature, pressure, humidity, roll, pitch and yaw values from **Message Queuing Telemetry Transport (MQTT)** broker and sends the values to data table in PostgreSQL database.
* apiHandler.py defines **Representational State Transfer Application Programming Interfaces (REST API)**.
* dataRetriever.py retrieves data from data table in PostgreSQL database based on **Uniform Resource Locators (URL)**. 
* dashboard.py designs and builds the dashboard. 

The demo is divided into 3 steps to facilitate conceptual understanding. Following are the 3 steps:
1. Publish and subscribe
> * sensorDataHandler.py
> * publisher.py
> * subscriber.py

2. Implement REST API
> * apiHandler.py
> * dataRetriever.py

3. Implement dashboard
> * dashboard.py

**NOTE:** _.gitignore_ and _requirements.txt_ are files required to deploy the demo on Heroku cloud.
_.gitignore_ contains folders and files that should be ignored while deploying the demo on Heroku cloud. Heroku application reads this file and ignores the content in it. _requirements.txt_ contains all python libraries required to run the demo. Heroku application reads this file and installs the python libraries in it.