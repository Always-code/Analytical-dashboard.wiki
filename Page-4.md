# Functions and API

This section describes the functions and API used in this demo. 

### on_connect
on_connect **(client,userdata,flags,rc)**
> This function is associated with _on_connect_ callback using the command _client.on_connect = on_connect_

> In this demo, this function prints a message when client connection on the subscriber side  is established with MQTT broker.

> **Parameters:** 
> * client : **_str_**,client instance for this callback.
> * userdata : _**as defined by the user**_, contains user defined data.
> * flags : **_dict_**, response flags set by the broker.
> * rc : **_int_**, contains the connection result.

> **NOTE:** For more information on this callback function, visit _https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php_

### on_log
on_log **(client, userdata, level, buffer)**
> This function is associated with _on_log_ callback using the command _client.on_log = on_log_

> After subscriber side client connection is established with MQTT broker, a log is generated. This log contains information related to MQTT communication protocol. In this demo, the _on_log_ function prints this information.

> **Parameters:** 
> * client : **_str_**,client instance for this callback.
> * userdata : _**as defined by the user**_, contains user defined data.
> * level : **_str_**, provides the severity of the message.
> * buffer : **_str_**, contains the message.

> **NOTE:** For more information on this callback function, visit _https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php_

### on_message
on_message **(client, userdata, message)**
> This function is associated with _on_message_ callback using the command _client.on_message = on_message_

> In this demo, this function takes json data from MQTT broker, converts it into python object and inserts the data into data table in PostgreSQL database.

> **Parameters:** 
> * client : **_str_**,client instance for this callback.
> * userdata : _**as defined by the user**_, contains user defined data.
> * message : **_class with members topic, payload, qos, retain_**. This is an instance of MQTT message.

> **NOTE:** For more information on this callback function, visit _https://www.eclipse.org/paho/index.php?page=clients/python/docs/index.php_

### AllResourceEngpoints

