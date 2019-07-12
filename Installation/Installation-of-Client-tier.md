[Home](Home) / [Installation](Installation) / [Client Tier](Installation-of-Client-tier)

### The PxStat Application Client Tier Installation and set up of Open IIS.

Please read the [Requirements](Installation-Requirements) first.

### Create the `client` folder where to copy the client source code

![image](https://user-images.githubusercontent.com/5030226/60878935-9dc03b00-a238-11e9-821a-172a03692841.png)

### Create the `logs` folder where to store the IIS logging

![image](https://user-images.githubusercontent.com/5030226/60878985-b0d30b00-a238-11e9-9b99-5e60d8033a63.png)

### Open IIS 

Select `Internet Information Servies (IIS) Manager` from the `Tools` menu on the Server Manager dashboard.

![image](https://user-images.githubusercontent.com/5030226/60879016-bfb9bd80-a238-11e9-9ce0-67c8ec328398.png)

### Add your SSL Certificate

![image](https://user-images.githubusercontent.com/5030226/60879094-e1b34000-a238-11e9-94ca-cd977a160192.png)

### Import your selected certificate. 

![image](https://user-images.githubusercontent.com/5030226/60879149-fc85b480-a238-11e9-9f79-2de8a6136503.png)


### Create new Website. 

![image](https://user-images.githubusercontent.com/5030226/60879185-0e675780-a239-11e9-9e65-195b0d9b8730.png)

### Go to the new website

![image](https://user-images.githubusercontent.com/5030226/60879220-20e19100-a239-11e9-8d24-64193f1df49a.png)

### Add HTTPS binding

![image](https://user-images.githubusercontent.com/5030226/60879336-5ab29780-a239-11e9-815a-0a4bfd404cd7.png)

## Check default documents

![image](https://user-images.githubusercontent.com/5030226/60879372-6b630d80-a239-11e9-9f8e-370f3190521f.png)

### Setup Logging

![image](https://user-images.githubusercontent.com/5030226/60879424-7f0e7400-a239-11e9-87d2-364e36792293.png)

### Add HTTP to HTTPs rewrite rule (from web config)
TO REMOVE BECAUSE EMBEDDED DIN WEB.CONFIG

![image](https://user-images.githubusercontent.com/5030226/60879514-abc28b80-a239-11e9-99b2-8ad70b37c0a0.png)

![rule1](https://user-images.githubusercontent.com/5030226/60879651-f0e6bd80-a239-11e9-824a-1ea7964061c1.png)

![rule2](https://user-images.githubusercontent.com/5030226/60879660-f3491780-a239-11e9-8116-2adc2e3c6111.png)

![rule3](https://user-images.githubusercontent.com/5030226/60879663-f512db00-a239-11e9-87ae-09a7d176f967.png)

![rule4](https://user-images.githubusercontent.com/5030226/60879674-fb08bc00-a239-11e9-8adb-fe5e392847f5.png)

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>











