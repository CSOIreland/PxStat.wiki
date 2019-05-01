# **Sequence for Creating Client side configuration**.
---------------------------
**1.** Create IIS folders.


[[/images/Installation-Client/createiis.png]]

[[/images/Installation-Client/createiis2.png]]

**2.** Go to IIS 
       Add SSL Certificate

 [[/images/Installation-Client/servercert.png]]

**3.** Import 

[[/images/Installation-Client/importcert.png]]


**4.** Create new Website. 

[[/images/Installation-Client/addwebsite.png]]


**5.** Go to the new website

[[/images/Installation-Client/addwebsite.png]]


**6.** Add HTTPS binding


[[/images/Installation-Client/defaultdoc.png.png]]


**7.** Check default documents

[[/images/Installation-Client/userdetails.png]]

**8.** Setup Logging

[[/images/Installation-Client/logging.png]]


**9.** Add HTTP to HTTPs rewrite rule (from web config)

[[/images/Installation-Client/inboundrule.png]]

[[/images/Installation-Client/rule1.png]]

[[/images/Installation-Client/rule2.png]]

[[/images/Installation-Client/rule1=3.png]]

[[/images/Installation-Client/rule4.png]]














