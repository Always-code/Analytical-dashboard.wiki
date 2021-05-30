# Server side implementation

This section explains 4 python codes required to complete step 1. 

### sensorDataHandler.py
* This python code is written in Visual Studio Code IDE.
* This code creates a new data table in PostgreSQL database.
* In this code, following steps are completed:
> 1. Import _psycopg2_ python library. This library is the PostgreSQL database adaptor for python programming language. 
> 2. Connect to PostgreSQL database with _sslmode_ = 'require'. Visit _https://www.postgresql.org/docs/current/ssl-tcp.html_ for more information on **Secured Sockets Layer (SSL)** modes in PostgreSQL.

> **NOTE:** For more information on classes _psycopg2.connect_ and _psycopg2.cursor, visit _https://www.psycopg.org/docs/index.html_

### publisher.py
* This python code is written in Geany in VNC viewer. 
* This code reads temperature, pressure, humidity, roll, pitch and yaw values from Sense-Hat module.
* In this code, following steps are completed:
> 1. Import _paho.mqtt.client_, _random_, _time_, _datetime_, _json_ and _sense_hat_ python libraries. For more information on paho, visit _https://www.eclipse.org/paho/_. For more information on Sense-Hat, visit _https://pythonhosted.org/sense-hat/_
> 2. Define MQTT broker.
> 3. Define MQTT client. This is the client on the publisher side. 
> 4. Connect MQTT client to MQTT broker.
> 5. Read temperature, pressure, humidity, roll, pitch and yaw values from Sense-Hat module as a python object. 
> 6. Covert the python object into json string and publish data to MQTT broker. 

> **NOTE:** In this demo, **Quality of Service (qos)** level in MQTT is equal to 0. For more information on qos levels, visit _https://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels/_

### subscriber.py
* This python code is written in Visual Studio Code IDE.
* This code takes temperature, pressure, humidity, roll, pitch and yaw values from MQTT broker and sends the values to data table in PostgreSQL database. 
* In this code, following steps are completed:
> 1. Import _paho.mqtt.client_, _random_, _time_, _datetime_, _json_ and _sense_hat_ python libraries. For more information on paho, visit _https://www.eclipse.org/paho/_. For more information on Sense-Hat, visit _https://pythonhosted.org/sense-hat/_
> 2. Define MQTT broker.
> 3. Define MQTT client. This is the client on the subscriber side.
> 4. Connect MQTT client to MQTT broker.
> 5. Implement 3 callbacks, explained as follows:
> > 1. _client.on_connect_
> > > This function prints a message when subscriber side client connection is established with MQTT broker. 
> > 2. _client.on_log_
> > > After subscriber side client connection is established with MQTT broker, a log is generated. This log contains information related to MQTT communication protocol. The _on_log_ function prints this information. 
> > 3. _client.on_message_
> > > This function takes json data from MQTT broker, converts it into python object and inserts the data into data table in PostgreSQL database.
> 6. Call _client.loop_start_ function
> 7. Subscribe to MQTT topic
> 8. Call _client.loop_stop_ function

>**Note:** For more information on MQTT callbacks, visit _https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php_

### apiHandler.py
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