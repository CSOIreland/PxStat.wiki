***
[Home](Home) / [Update](Update) / [IIS](Update-IIS)

This documentation shows how to update Web applications in IIS when migrating from .NET Framework 4.X.X to .NET 6.


Prerequisites:

1. Download hosting bundle for .NET6 IIS: 

https://download.visualstudio.microsoft.com/download/pr/df42b901-8ce2-4131-941a-b3fa094ff3d8/556da65f7a2f6164bf3df932e030898a/dotnet-sdk-6.0.408-win-x64.exe


2. Run the executable to install the hosting bundle.
***


1. Create a directory for the website (i.e. the physical path, see below) and then create the website.


![image](https://github.com/CSOIreland/PxStat/assets/85613974/09bcae09-2b75-4890-9de4-2e65f9e31ea1)


2. Open a command prompt and cd to the physical path of the website. Create public and private directories.
Make hard links from the public and private directories to the server directory using the commands:

    **mklink /j public server**

    **mklink /j private server**


3. Add Authentication for public i.e. Anonymous Authentication Enabled and ASP.NET Impersonation Disabled: 


![image](https://github.com/CSOIreland/PxStat/assets/85613974/a2568262-1a40-4313-b944-bc8f3758a7c4)


4. Add Authentication for private i.e. Anonymous Authentication Disabled and ASP.NET Impersonation Enabled:


![image](https://github.com/CSOIreland/PxStat/assets/85613974/b9fa9403-f6b6-4fab-a39c-1a16a287eea7)


5. Create a new application pool with the .NET CLR Version: No Managed Code for the public hard link.


![image](https://github.com/CSOIreland/PxStat/assets/85613974/28cb51dd-9cf7-4afa-8990-86feb254e6b7)


6. Select Advanced Settings for the application pool and change the identity from ApplicationPoolIdentity to a custom account:


![image](https://github.com/CSOIreland/PxStat/assets/85613974/4d96149a-a83c-4ef1-bdb5-4204cfa81151)


7. Add a custom account, for example, TEST_DOMAIN/testUser where TEST_DOMAIN is the domain of the user and testUser is the user for the application pool:


![image](https://github.com/CSOIreland/PxStat/assets/85613974/63496b8e-c60e-4007-8583-7d271500e810)


8. Change the Maximum Worker Processes from 1 to 0:


![image](https://github.com/CSOIreland/PxStat/assets/85613974/a7921cdb-cce9-4b50-a740-3913010bee13)


9. Repeat steps 5. to 8. for the creation a new application pool with the .NET CLR Version: No Managed Code for the private hard link.


10. Add the user used in the Identity of the application pools to the Performance Monitor Users Group:


![image](https://github.com/CSOIreland/PxStat/assets/85613974/85c0f340-1747-46c7-893d-74f430490e18)


11. Check that Site Binding for https on port 443 has the appropriate SSL Certificate:


![image](https://github.com/CSOIreland/PxStat/assets/85613974/98b15fa7-43fd-49df-a447-c71f43ad2e7f)
