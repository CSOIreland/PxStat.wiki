Please read the [Requirements](Installation-Requirements) first.

### Download and install the [.NET Framework 4.7.2 Runtime](https://dotnet.microsoft.com/download/dotnet-framework/net472) (or higher)

### Create a `server` folder to store your Server side files.

[[/images/Installation-Server/createiis.png]]

### Open Command Prompt and go to the `ws `folder created above

### Run the following code to create the `public `and `private `Hard Links / Directory Junctions
`mklink /j private server` 

`mklink /j public server`

**Hard Links.** A hard link is the file system representation of a file by which more than one path references a single file in the same volume. 
**N.B.**  You will need to be logged into the Command Prompt as an  **Administrator**.

 [[/images/Installation-Server/hardlink.png]]

### Copy compiled/published server content 

[[/images/Installation-Server/copy.png]]

### Install SSL Certificate in IIS (Declan to include documentation)

### Add the Website in IIS

[[/images/Installation-Server/addwebsite.png]]


### Add HTTPS binding

[[/images/Installation-Server/binding.png]]


### Convert `private `and `public `folders to Applications

[[/images/Installation-Server/converttoapp.png]]


### Logging

Implement this at the `PxStat WS` level.

[[/images/Installation-Server/logging.png]]

[[/images/Installation-Server/logging2.png]]

### Install IIS module for Windows Authentication
To access IIS click on your Start menu and double click on `Server Manager`.

[[/images/Installation-Server/start.png]]

### Select `Add Roles and features`

[[/images/Installation-Server/installiismodule.png]]

### Click on Next to continue.

[[/images/Installation-Server/installiismodule2.png]]

### Click on Next to continue.

[[/images/Installation-Server/installiismodule3.png]]

### Select `Windows Authentication` within the security options

[[/images/Installation-Server/installiismodule4.png]]

### Install, close and open IIS
Select `Internet Information Servies (IIS) Manager` from the `Tools` menu on the Server Manager dashboard.

[[/images/Installation-Server/iis.png]]

### Select the Authentication option for the private application.

[[/images/Installation-Server/iis2.png]]

### Enable Windows Authentication.

[[/images/Installation-Server/installiismodule5.png]]

### Click on `OK` to continue.

[[/images/Installation-Server/installiismodule6.png]]

### Click on `OK` to continue.

[[/images/Installation-Server/installiismodule7.png]]

Replace next slides with the .NET Framework 4.7.2 installation and move the installation to the top
Add installation of URL ReWrite
https://www.iis.net/downloads/microsoft/url-rewrite

### Click on `Next` to  continue.

[[/images/Installation-Server/installiismodule8.png]]


### Click on Install to continue.

[[/images/Installation-Server/installiismodule9.png]]

<hr>

<p align="right">
<a href="#Installation-of-Server-tier">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>