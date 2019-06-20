# **Installation of Client side Server**.

The present documentation is based on on the following environment:
* Microsoft Windows Server 2012 R2 Standard, Version 6.2 (Build 9200) 
* IIS 8.5 - Internet Information Services (Version 8.5.9600.16384)

### Create folders to store your Client side files.


[[/images/Installation-Client/createiis.png]]

[[/images/Installation-Client/createiiss2.png]]

### Open IIS 

Select `Internet Information Servies (IIS) Manager` from the `Tools` menu on the Server Manager dashboard.

[[/images/Installation-Server/iis.png]]

### Add your SSL Certificate

 [[/images/Installation-Client/servercert.png]]

### Import your selected certificate. 

[[/images/Installation-Client/importcert.png]]


### Create new Website. 

[[/images/Installation-Client/addwebsite.png]]


### Go to the new website

[[/images/Installation-Client/newwebsite.png]]


### Add HTTPS binding


[[/images/Installation-Client/savebindings.png]]


## Check default documents

[[/images/Installation-Client/defaultdoc.png]]

### Setup Logging

[[/images/Installation-Client/logging.png]]


### Add HTTP to HTTPs rewrite rule (from web config)
TO REMOVE BECAUSE EMBEDDED DIN WEB.CONFIG

[[/images/Installation-Client/inboundrule.png]]

[[/images/Installation-Client/rule1.png]]

[[/images/Installation-Client/rule2.png]]

[[/images/Installation-Client/rule3.png]]

[[/images/Installation-Client/rule4.png]]














