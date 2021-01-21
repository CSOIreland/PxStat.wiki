[Home](Home) / [Installation](Installation) / [Client Tier](Installation-of-Client-tier)

### The PxStat Application Client Tier Installation and set up of Open IIS.

Please read the [Requirements](Requirements) first.

### Download and install the [URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite) module for IIS.

### Create the `inetpub/pxstat/client` folder where to copy the source code of the Client tier.

![image](https://user-images.githubusercontent.com/5030226/60878935-9dc03b00-a238-11e9-821a-172a03692841.png)

### Create the `inetpub/logs/pxstat/client` folder where to store the IIS logging.

![image](https://user-images.githubusercontent.com/5030226/60878985-b0d30b00-a238-11e9-9b99-5e60d8033a63.png)

### Open IIS. 

Select `Internet Information Servies (IIS) Manager` from the `Tools` menu on the Server Manager dashboard.

![image](https://user-images.githubusercontent.com/5030226/60879016-bfb9bd80-a238-11e9-9ce0-67c8ec328398.png)

### Open the Server Certificates at the root level of the IIS Server.

![image](https://user-images.githubusercontent.com/5030226/60879094-e1b34000-a238-11e9-94ca-cd977a160192.png)

### Import the SSL Certificate for your domain. 

![image](https://user-images.githubusercontent.com/53212047/61707123-ac7f1580-ad41-11e9-8685-f7a4b97783d2.png)

### Create new Website. 

![image](https://user-images.githubusercontent.com/5030226/60879185-0e675780-a239-11e9-9e65-195b0d9b8730.png)

### Go to the new website.

![image](https://user-images.githubusercontent.com/5030226/60879220-20e19100-a239-11e9-8d24-64193f1df49a.png)

### Add HTTPS binding against your SSL Certificate.

![image](https://user-images.githubusercontent.com/5030226/60879336-5ab29780-a239-11e9-815a-0a4bfd404cd7.png)

## Check that `index.htm` and `index.html` are in the default documents.

![image](https://user-images.githubusercontent.com/5030226/60879372-6b630d80-a239-11e9-9f8e-370f3190521f.png)

### Setup Logging.

![image](https://user-images.githubusercontent.com/5030226/60879424-7f0e7400-a239-11e9-87d2-364e36792293.png)

### Add the HTTP_COOKIE Server Variable in order to handle shortcuts.
* Open the **URL Rewrite** module.
* Click on **View Server Variables...**.
* Click on **Add...** and type the Server variable name of **HTTP_COOKIE**.

![image](https://user-images.githubusercontent.com/53212047/73007293-3a78ad80-3e04-11ea-9421-98f5726cdcbe.png)

![image](https://user-images.githubusercontent.com/53212047/73007627-bf63c700-3e04-11ea-8298-9ac896a728fe.png)



