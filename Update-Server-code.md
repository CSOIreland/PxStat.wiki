[Home](Home) / [Update](Update) / [Server Code](Update-Server-code)

### How to update the Server Code to the [Latest Release](https://github.com/CSOIreland/PxStat/releases).

**N.B.** Before doing any update, it is recommended that you take a backup of your code and data.

Updating the Server Code is very straight forward but you must first ensure that your configuration and customisations are retained.
Compare the following files and merge any differences against the new downloaded code.

#### Dynamic Configuration.
* `\server\PxStat\Resources\Config\config.global.json`.
* `\server\PxStat\Resources\Config\config.server.json`.

#### Static Configuration.
* `\server\PxStat\Static.config`.

#### Firebase Configuration.
* `\server\PxStat\Resources\FirebaseKey.json`.

#### Web Configuration.
* `\server\PxStat\Web.config`.
* `\server\PxStat\Web.Dev.config`.
* `\server\PxStat\Web.Test.config`.
* `\server\PxStat\Web.Live.config`.

FYI, you can use the free comparison tool by **TortoiseGit** referenced in the [Developer Tools](https://github.com/CSOIreland/PxStat/wiki/Developer-Tools) Wiki page.

Compare the configuration files and merge any differences against the new downloaded one. Please leave in place any new entry and accept any removal.

Open the Solution `\server\PxStat.sln` and run **Publish PxStat** from the **Build** menu against the relevant environment (Dev, Test, Live). This will compile the code, transform the Web.config according to the relevant environment and copy all into the selected destination.

![image](https://user-images.githubusercontent.com/53212047/72919260-0e472900-3d3f-11ea-819c-e9041a2597a7.png)

If any issues arise, just roll-back the environment using your backup and log an [Issue](https://github.com/CSOIreland/PxStat/issues) describing the problem.

FYI, you can double check the Version of the Server Code by verifying the **Assembly Version** under the **Application Properties** in Visual Studio.

![image](https://user-images.githubusercontent.com/53212047/72919555-93324280-3d3f-11ea-9352-5a3af9f7ac58.png)

