
***
[Home](Home) / [Update](Update) / [IIS](Update-IIS)

1. Create a directory for the website (i.e. the physical path, see below) and then create the website.

![image](https://github.com/CSOIreland/PxStat/assets/85613974/a9144a38-f6ad-48c4-8049-d37e11e31eb9)

2. Open a command prompt and cd to the physical path of the website. Create public and private directories.
Make hard links from the public and private directories to the server directory using the command:

    **mklink /j public server**

    **mklink /j private server**

3. Create a new application pool with the .NET CLR Version: No Managed Code for the public hard link.

![image](https://github.com/CSOIreland/PxStat/assets/85613974/28cb51dd-9cf7-4afa-8990-86feb254e6b7)
