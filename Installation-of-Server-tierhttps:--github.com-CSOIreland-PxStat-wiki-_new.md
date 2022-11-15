[Home](Home) / [Installation](Installation) / [Server Tier](Installation-of-Server-tier)

### The PxStat Application Server Tier Installation and set up.

Please read the [Requirements](Installation-Requirements) first.

### Download and install the [.NET Framework 4.7.2 Runtime](https://dotnet.microsoft.com/download/dotnet-framework/net472) (or higher).

### Download and install the [URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite) module for IIS.

### Create a `inetpub/pxstat/ws/server` folder where to copy the compiled code of the Server tier. 
FYI, `ws` stands for Web-Service.

![createiis](https://user-images.githubusercontent.com/5030226/60879770-35725900-a23a-11e9-9bfe-5320a164c331.png)

### Open Command Prompt and go to the `ws` folder created above.

### Run the following code to create the `public `and `private `Hard Links / Directory Junctions
`mklink /j private server`. 

`mklink /j public server`.

**Hard Links.** A hard link is the file system representation of a file by which more than one path references a single file in the same volume. 
**N.B.**  You will need to be logged into the Command Prompt as an  **Administrator**.

![hardlink](https://user-images.githubusercontent.com/5030226/60879791-415e1b00-a23a-11e9-9cba-6bfff216febf.png)

### Compile the C# code according to the relevant environment (TD, UAT, Live) and publish into the `server `folder. 

![copy](https://user-images.githubusercontent.com/5030226/60879817-5470eb00-a23a-11e9-847e-f0c2afac9eea.png)

### Open the Server Certificates at the root level of the IIS Server.

![image](https://user-images.githubusercontent.com/5030226/60879094-e1b34000-a238-11e9-94ca-cd977a160192.png)

### Import the SSL Certificate for your domain. 

![image](https://user-images.githubusercontent.com/53212047/61707123-ac7f1580-ad41-11e9-8685-f7a4b97783d2.png)

### Add the Website in IIS
N.B. Take note of the `Application pool` name (i.e. `PxStat WS`). You will need this name later when setting the permission for the **Performance Monitor Users**.
![addwebsite](https://user-images.githubusercontent.com/5030226/60879836-60f54380-a23a-11e9-8905-17f30fc4d041.png)

### Add HTTPS binding against your SSL Certificate.

![binding](https://user-images.githubusercontent.com/5030226/60879856-681c5180-a23a-11e9-8b69-9bca86cf4485.png)


### Convert `private `and `public `folders to Applications.

![converttoapp](https://user-images.githubusercontent.com/5030226/60879872-710d2300-a23a-11e9-8f90-e72a1fde7b69.png)

### Open the `Advanced Settings` of the application pool `PxStat WS` and change the `Maximum Worker Processes` to `0`.
![image](https://user-images.githubusercontent.com/53212047/61700391-89019e00-ad34-11e9-965f-11bc2d0aaaa6.png)

### Logging.

Implement this at the `pxstat\ws` level only.

![logging](https://user-images.githubusercontent.com/5030226/60879892-7bc7b800-a23a-11e9-8129-2d2dafef5299.png)

![logging2](https://user-images.githubusercontent.com/5030226/60879922-8a15d400-a23a-11e9-974e-3cdbdaf841ba.png)

### Install IIS module for Windows Authentication.
To access IIS click on your Start menu and double click on `Server Manager`.

![start](https://user-images.githubusercontent.com/5030226/60879949-939f3c00-a23a-11e9-847e-cf9ae4aa2a9d.png)

### Select `Add Roles and features`.

![installiismodule](https://user-images.githubusercontent.com/5030226/60879971-9d28a400-a23a-11e9-917d-3f18a8d55705.png)

### Click on Next to continue.

![installiismodule2](https://user-images.githubusercontent.com/5030226/60880004-a7e33900-a23a-11e9-8a0b-57e1365474d6.png)

### Click on Next to continue.

![installiismodule3](https://user-images.githubusercontent.com/5030226/60880035-b2053780-a23a-11e9-891c-027b9f88c1f4.png)

### Select `Windows Authentication` within the security options.
.
![installiismodule4](https://user-images.githubusercontent.com/5030226/60880051-b92c4580-a23a-11e9-9e74-28ba81a6ef85.png)

### Install, close and open IIS.
Select `Internet Information Servies (IIS) Manager` from the `Tools` menu on the Server Manager dashboard.

![iis](https://user-images.githubusercontent.com/5030226/60880072-c77a6180-a23a-11e9-9ed0-4dd19c7222e3.png)

### Select the Authentication option for the private application.

![iis2](https://user-images.githubusercontent.com/5030226/60880083-cf3a0600-a23a-11e9-86c6-43ba154d7655.png)

### Enable Windows Authentication.

![installiismodule5](https://user-images.githubusercontent.com/5030226/60880098-d5c87d80-a23a-11e9-8167-c97d1c45e47e.png)

### Set **Extended Protection** to `Required` and select the **Enable Kernel-mode authentication**.

![installiismodule6](https://user-images.githubusercontent.com/5030226/60880109-dd882200-a23a-11e9-9b82-99e2d6c52944.png)

### Set `NTLM `as the only **Enabled Provider**.

![installiismodule7](https://user-images.githubusercontent.com/5030226/60880120-e4af3000-a23a-11e9-9442-522dfe20edc8.png)

### Open the `Configuration Editor` at the root level of your IIS Server.
Please note these settings can be tuned according to your environment and requirements.

* Browse to the `system.web/httpRuntime` section.
* Change the setting `maxRequestLength` to cap any request size. `maxRequestLength` is expressed in **KB** (Kilo Bytes). If you want to upload up to 10 MB files, then you must allow some extra Bytes (i.e. 1 MB) required by the JSON-RPC request, for a total of 11 MB = 11 * 1024 = **11264** KB.
* Change the setting `executionTimeout` to limit the execution time of any request. 

**N.B.** The `maxRequestLength` and `executionTimeout` at the Server level must be equal or greater than the `maxRequestLength` and `executionTimeout` set in the `Web.config` of the application:

```xml
	<system.web>
		<compilation debug="true" targetFramework="4.7.2" />
		<!-- executionTimeout (Seconds), maxRequestLength (KB)  -->
		<httpRuntime executionTimeout="3600" maxRequestLength="11264" targetFramework="4.7.2"/>
	</system.web>
```

![image](https://user-images.githubusercontent.com/53212047/61714971-f83aba80-ad53-11e9-840b-972c040357ec.png)

* Browse to the `system.webServer/security/requestFiltering` section.
* Change the setting `requestLimits/maxAllowedContentLength` to cap any request size. `maxAllowedContentLength` is expressed in **B** (Bytes). If you want to upload up to 10 MB files, then you must allow some extra Bytes (i.e. 1 MB) required by the JSON-RPC request, for a total of 11 MB = 11 * 1024 * 1024 = **11534336** Bytes.

**N.B.** The `maxAllowedContentLength` at the Server level must be equal or greater than the `maxAllowedContentLength` set in the `Web.config` of the application:

```xml
	<security>
		<requestFiltering>
			<!-- maxAllowedContentLength (B) -->
			<requestLimits maxAllowedContentLength="11534336" />
		</requestFiltering>
	</security>
```

![image](https://user-images.githubusercontent.com/53212047/61702895-74270980-ad38-11e9-9692-05e1f96fb906.png)

### Add the `Application pool` name (i.e. `PxStat WS`) to the **Performance Monitor Users** group.
* You must browse the website at least once to initiate the relative AppPool
* Change the Location to be the local Server.
* Add the user by typing `IIS APPPOOL\PxStat WS` and click on Check Names to validate.

![image](https://user-images.githubusercontent.com/53212047/97722870-0e8d0580-1ac3-11eb-866d-5ecf279394dd.png)

* Open the **Command Line** or **PowerShell** as **Administrator**.

![image](https://user-images.githubusercontent.com/53212047/97717593-e26e8600-1abc-11eb-801d-913dfe52641e.png)

* Run `iisreset` for all changes to take immediately effect.

![image](https://user-images.githubusercontent.com/53212047/102381954-c28a1780-3fc1-11eb-9673-f7db3689569a.png)


