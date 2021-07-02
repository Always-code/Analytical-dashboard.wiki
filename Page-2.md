# Step 1 - Server side implementation 

This section explains 4 python codes required to complete step 1. 

### sensorDataHandler.py
* This python code is written in Visual Studio Code IDE.
* This code creates a new data table in PostgreSQL database.
* In this code, following steps are implemented:
> 1. Import _psycopg2_ python library. This library is the PostgreSQL database adaptor for python programming language. 
> 2. Connect to PostgreSQL database with _sslmode_ = 'require'. Visit _https://www.postgresql.org/docs/current/ssl-tcp.html_ for more information on **Secured Sockets Layer (SSL)** modes in PostgreSQL.
> 3. Create a data table and specify its column names and data types based on your requirement. 

> >**NOTE:** For more information on classes _psycopg2.connect_ and _psycopg2.cursor_, visit _https://www.psycopg.org/docs/index.html_

### publisher.py
* This python code is written in Geany, which is accessed using VNC viewer. 
* This code reads temperature, pressure, humidity, roll, pitch and yaw values from Sense-Hat module.
* In this code, following steps are implemented:
> 1. Import _paho.mqtt.client_, _random_, _time_, _datetime_, _json_ and _sense_hat_ python libraries. For more information on paho, visit _https://www.eclipse.org/paho/_. For more information on Sense-Hat, visit _https://pythonhosted.org/sense-hat/_
> 2. Define MQTT broker.
> 3. Define MQTT client. This is the client on the publisher side. 
> 4. Connect MQTT client to MQTT broker.
> 5. Read temperature, pressure, humidity, roll, pitch and yaw values from Sense-Hat module as a python object. 
> 6. Covert the python object into json string and publish data to MQTT broker. 

> >**NOTE:** In this demo, **Quality of Service (qos)** level in MQTT is equal to 0. You can select this value as 0, 1 or 2 based on your requirement. For more information on qos levels, visit _https://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels/_

### subscriber.py
* This python code is written in Visual Studio Code IDE.
* This code takes temperature, pressure, humidity, roll, pitch and yaw values from MQTT broker and sends the values to data table in PostgreSQL database. 
* In this code, following steps are implemented:
> 1. Import _paho.mqtt.client_, _random_, _time_, _datetime_, _json_ and _sense_hat_ python libraries. For more information on paho, visit _https://www.eclipse.org/paho/_. For more information on Sense-Hat, visit _https://pythonhosted.org/sense-hat/_
> 2. Define MQTT broker.
> 3. Define MQTT client. This is the client on the subscriber side.
> 4. Connect MQTT client to MQTT broker.
> 5. Implement 3 callback functions (_on_connect_, _on_log_, _on_message_). For more information on these functions, refer section 'Functions and Classes' in this document.
> 6. Implement _client.loop_start_ method. (This method starts the loop by calling the built-in loop() function which reads the receive and send buffers.)
> 7. Subscribe to MQTT topic.
> 8. Implement _client.loop_stop_ method. (This method stops the loop.)

> >**NOTE:** For more information on MQTT callbacks, visit _https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php_

### apiHandler.py
* This python code is written in Visual Studio Code IDE.
* This code defines 3 API resources.
* In this code, following steps are implemented:
> 1. Import _flask, flask_restful, psycopg2, pandas, paho.mqtt.client_ python libraries.
> 2. Connect to PostgreSQL database using _psycopg2.connect_ function. For more information on this function, visit _https://www.psycopg.org/docs/connection.html_
> 3. Define Flask application.
> 4. Define 3 classes (_AllResourceEndpoints_, _MachineData_, _MachineDataLast_) inherited from parent class 'Resource'. For more information on these classes, refer section 'Functions and Classes' in this document.
> 5. Add resources to API. 

> **NOTE:** _AllResourceEndpoints_, _MachineData_, _MachineDataLast_ are class names. You can select your own class names. 