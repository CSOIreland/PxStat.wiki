
***
[Home](Home) / [Update](Update) / [IIS](Update-IIS)

1. Create a directory for the website (i.e. the physical path, see below) and then create the website.

![image](https://github.com/CSOIreland/PxStat/assets/85613974/a9144a38-f6ad-48c4-8049-d37e11e31eb9)

2. Open a command prompt and cd to the physical path of the website. Create public and private directories.
Make hard links from the public and private directories to the server directory using the commands:

    **mklink /j public server**

    **mklink /j private server**

3. Create a new application pool with the .NET CLR Version: No Managed Code for the public hard link.

![image](https://github.com/CSOIreland/PxStat/assets/85613974/28cb51dd-9cf7-4afa-8990-86feb254e6b7)

4. Select Advanced Settings for the application pool and change the identity from ApplicationPoolIdentity to a custom account:

![image](https://github.com/CSOIreland/PxStat/assets/85613974/4d96149a-a83c-4ef1-bdb5-4204cfa81151)

5. Add a custom account, for example, TEST_DOMAIN/testUser where TEST_DOMAIN is the domain of the user and testUser is the user for the application pool:

![image](https://github.com/CSOIreland/PxStat/assets/85613974/63496b8e-c60e-4007-8583-7d271500e810)

6. Change the Maximum Worker Processes from 1 to 0:

![image](https://github.com/CSOIreland/PxStat/assets/85613974/a7921cdb-cce9-4b50-a740-3913010bee13)

7.
