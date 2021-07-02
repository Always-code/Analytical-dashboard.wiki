# Step 2 - Client side application 

This section explains 2 python codes required to implement step 2. 

### dataRetriever.py
* This python code is written in Visual Studio Code IDE.
* This code retrieves data from data table in PostgreSQL database. 
* In this code, following steps are implemented:
> 1. Import _pandas, psycopg2, requests, json_ python libraries. 
> 2. Define your Heroku domain name. 
> 3. Implement 2 functions (_sensorData_, _sensorData200_). For more information on these functions, refer 'Functions and Classes' section in this document. 

> >**NOTE:** _sensorData_ and _sensorData200_ are function names. You can choose your own function names.  

### dashboard.py
* This python code is written in Visual Studio Code IDE.
* This code constructs a user-interactive dashboard. 
* In this code, following steps are implemented:
> 1. Import _dash_, _dash_core_components_, _dash_html_components_, _dash_exceptions_, _dash_dependencies_, _plotly_, _matplotlib_, _numpy_, _pandas_, _datetime_ python libraries.
> 2. Import dataRetriever.py file
> 3. Define Dash application and a variable to deploy this application on a server. 
> 4. Define an external stylesheet. 
> 5. Identify variables most frequently used in the code. Declare these as global variables. 
> 6. Define application layout using _app.layout_ based on the contents you want in your dashboard. For more information on dash application layouts, visit _https://dash.plotly.com/layout_
> 7. Write a function to obtain current time in seconds. This is required because all parameters in this demo are plotted real-time against time. 
> 8. Write callback functions. In this demo, 6 callback functions are written. Callback functions are python functions that make dash applications interactive. For more information on the callback functions used in this demo, refer to 'Functions and Classes' section in this document. For more information on dash callback functions, visit _https://dash.plotly.com/basic-callbacks_