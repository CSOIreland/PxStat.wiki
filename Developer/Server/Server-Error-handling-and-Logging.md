[Home](Home) / [Developer](Developer) / [Error handling and Logging](Server-Error-handling-and-Logging)

### **Server Error** handling and Logging with **log4Net **description.

### Logging
PxStat uses the Apache log4Net framework for logging events. Details at https://logging.apache.org/log4net/ . The framework has its own config file at Resources/log4Net.config.
Log4Net will log a variety of events depending on the particular configuration set. Please refer to log4net documentation for details.

### Errors
Specific error messages to be returned to the API are defined in Resources/Error.cs. Precise error details are not returned to the API for reasons of security.

### Error handling
The BaseTemplate classes each have a try,catch,finally structure. All errors thrown within the application are caught here.


<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>
