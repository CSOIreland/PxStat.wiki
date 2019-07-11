[Home](Home) / [Installation](Installation) / [Server Tier](Installation-of-Server-tier)

### The PxStat Application Server Tier Installation and set up.

Please read the [Requirements](Installation-Requirements) first.

### Download and install the [.NET Framework 4.7.2 Runtime](https://dotnet.microsoft.com/download/dotnet-framework/net472) (or higher)

### Create a `server` folder to store your Server side files.

![createiis](https://user-images.githubusercontent.com/5030226/60879770-35725900-a23a-11e9-9bfe-5320a164c331.png)

### Open Command Prompt and go to the `ws `folder created above

### Run the following code to create the `public `and `private `Hard Links / Directory Junctions
`mklink /j private server` 

`mklink /j public server`

**Hard Links.** A hard link is the file system representation of a file by which more than one path references a single file in the same volume. 
**N.B.**  You will need to be logged into the Command Prompt as an  **Administrator**.

![hardlink](https://user-images.githubusercontent.com/5030226/60879791-415e1b00-a23a-11e9-9cba-6bfff216febf.png)

### Copy compiled/published server content 

![copy](https://user-images.githubusercontent.com/5030226/60879817-5470eb00-a23a-11e9-847e-f0c2afac9eea.png)

### Install SSL Certificate in IIS (Declan to include documentation)

### Add the Website in IIS

![addwebsite](https://user-images.githubusercontent.com/5030226/60879836-60f54380-a23a-11e9-8905-17f30fc4d041.png)


### Add HTTPS binding

![binding](https://user-images.githubusercontent.com/5030226/60879856-681c5180-a23a-11e9-8b69-9bca86cf4485.png)


### Convert `private `and `public `folders to Applications

![converttoapp](https://user-images.githubusercontent.com/5030226/60879872-710d2300-a23a-11e9-8f90-e72a1fde7b69.png)


### Logging

Implement this at the `PxStat WS` level.

![logging](https://user-images.githubusercontent.com/5030226/60879892-7bc7b800-a23a-11e9-8129-2d2dafef5299.png)

![logging2](https://user-images.githubusercontent.com/5030226/60879922-8a15d400-a23a-11e9-974e-3cdbdaf841ba.png)

### Install IIS module for Windows Authentication
To access IIS click on your Start menu and double click on `Server Manager`.

![start](https://user-images.githubusercontent.com/5030226/60879949-939f3c00-a23a-11e9-847e-cf9ae4aa2a9d.png)

### Select `Add Roles and features`

![installiismodule](https://user-images.githubusercontent.com/5030226/60879971-9d28a400-a23a-11e9-917d-3f18a8d55705.png)

### Click on Next to continue.

![installiismodule2](https://user-images.githubusercontent.com/5030226/60880004-a7e33900-a23a-11e9-8a0b-57e1365474d6.png)

### Click on Next to continue.

![installiismodule3](https://user-images.githubusercontent.com/5030226/60880035-b2053780-a23a-11e9-891c-027b9f88c1f4.png)

### Select `Windows Authentication` within the security options

![installiismodule4](https://user-images.githubusercontent.com/5030226/60880051-b92c4580-a23a-11e9-9e74-28ba81a6ef85.png)

### Install, close and open IIS
Select `Internet Information Servies (IIS) Manager` from the `Tools` menu on the Server Manager dashboard.

![iis](https://user-images.githubusercontent.com/5030226/60880072-c77a6180-a23a-11e9-9ed0-4dd19c7222e3.png)

### Select the Authentication option for the private application.

![iis2](https://user-images.githubusercontent.com/5030226/60880083-cf3a0600-a23a-11e9-86c6-43ba154d7655.png)

### Enable Windows Authentication.

![installiismodule5](https://user-images.githubusercontent.com/5030226/60880098-d5c87d80-a23a-11e9-8167-c97d1c45e47e.png)

### Click on `OK` to continue.

![installiismodule6](https://user-images.githubusercontent.com/5030226/60880109-dd882200-a23a-11e9-9b82-99e2d6c52944.png)

### Click on `OK` to continue.

![installiismodule7](https://user-images.githubusercontent.com/5030226/60880120-e4af3000-a23a-11e9-9442-522dfe20edc8.png)

Replace next slides with the .NET Framework 4.7.2 installation and move the installation to the top
Add installation of URL ReWrite
https://www.iis.net/downloads/microsoft/url-rewrite

### Click on `Next` to  continue.

![installiismodule8](https://user-images.githubusercontent.com/5030226/60880138-ee389800-a23a-11e9-83b5-025abe600b43.png)


### Click on Install to continue.

![installiismodule9](https://user-images.githubusercontent.com/5030226/60880157-f55fa600-a23a-11e9-9d3b-d4851c06e7d0.png)

<hr>

<p align="right">
<a href="#">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>