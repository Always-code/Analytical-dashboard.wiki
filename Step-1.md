# Publish and subscribe

This section explains 3 python codes required to complete step 1. 

### createtable.py
* This code is written in Visual Studio Code IDE.
* This python code creates a new data table in PostgreSQL database.
* In this code, following steps are completed:
> * Import _psycopg2_ python library. This library is the PostgreSQL database adaptor for python programming language. 
> * Connect to PostgreSQL database with _sslmode_ = 'require'. Visit _https://www.postgresql.org/docs/current/ssl-tcp.html_ for more information on **Secured Sockets Layer (SSL)** modes in PostgreSQL.

> **NOTE:** For more information on classes _psycopg2.connect_ and _psycopg2.cursor, visit _https://www.psycopg.org/docs/index.html_

### publish.py
* This code is written in Geany in VNC viewer. 
* This python code reads temperature, pressure, humidity, roll, pitch and yaw values from Sense-Hat module.
* In this code, following steps are completed:
> * Import _paho.mqtt.client_, _random_, _time_, _datetime_, _json_ and _sense_hat_ python libraries. For more information on paho, visit _https://www.eclipse.org/paho/_. For more information on Sense-Hat, visit _https://pythonhosted.org/sense-hat/_
> * Define MQTT broker.
> * Define MQTT client. This is the client on the publisher side. 
> * Connect MQTT client to MQTT broker.
> * Read temperature, pressure, humidity, roll, pitch and yaw values from Sense-Hat module as a python object. 
> * Covert the python object into json string and publish data to MQTT broker. 

> **NOTE:** In this demo, **Quality of Service (qos)** level in MQTT is equal to 0. For more information on qos levels, visit _https://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels/_

### subscribe.py
* This code is written in Visual Studio Code IDE.
* This python code takes temperature, pressure, humidity, roll, pitch and yaw values from MQTT broker and sends the values to data table in PostgreSQL database. 
* In this code, following steps are completed:
> * Import _paho.mqtt.client_, _random_, _time_, _datetime_, _json_ and _sense_hat_ python libraries. For more information on paho, visit _https://www.eclipse.org/paho/_. For more information on Sense-Hat, visit _https://pythonhosted.org/sense-hat/_
> * Define MQTT broker.
> * Define MQTT client. This is the client on the subscriber side.
> * Connect MQTT client to MQTT broker.
> * Implement 3 callbacks, explained as follows:
> > 1. _client.on_connect_
> > > This function prints a message when subscriber side client connection is established with MQTT broker. 
> > 2. _client.on_log_
> > > After subscriber side client connection is established with MQTT broker, a log is generated. This log contains information related to MQTT communication protocol. The _on_log_ function prints this information. 
> > 3. _client.on_message_
> > > This function takes json data from MQTT broker, converts it into python object and inserts the data into data table in PostgreSQL database. 