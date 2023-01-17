## Checklist to perform a Release

### Step 1. SVN
- [ ] Merge the Branch into the Trunk
- [ ] Right-click the `TortoiseSVN` >> `Check for modifications` against the SVN Trunk to list all changes
- [ ] Diff (merge where appropriate) the **Client** configuration files `client\config\*.json`
- [ ] Update the **Client** version **X.Y.Z** in the file `client\js\app.constant.js`:
````json
const C_APP_VERSION = "X.Y.Z";
````
- [ ] Diff (merge where appropriate) the **Server** configuration files in the `server\PxStat\Web.*.config`
- [ ] Diff (merge where appropriate) the **Global** configuration files in the `server\PxStat\Resources\Config\config.global.*.json`
- [ ] Diff (merge where appropriate) the **Firebase** configuration files in the `server\PxStat\Resources\FirebaseKey.*.json`
- [ ] Update the **Server** version **X.Y.Z** in the file `server\PxStat\Properties\AssemblyInfo.cs`:
````json
[assembly: AssemblyVersion("X.Y.Z")]
[assembly: AssemblyFileVersion("X.Y.Z")]
````
- [ ] Commit any above change into Trunk
- [ ] Create a Tag against the relevant version
- [ ] Create a Branch against the **next** relevant version

### Step 2. Deployment
**N.B.** The following procedure must be repeated for every environment, starting from `Test`. If successful, then proceed with the `Live` one.
**N.B.** Take a backup of the currently deployed system.

  #### Server Code
  - [ ] Enable the maintenance mode by setting the key `API_JSONRPC_MAINTENANCE` to `TRUE` in the **Web.config**. This is highly recommended for the `Live` environment to freeze the application and avoid any issue during the upgrade of all Tiers (Server, Database, Client).
  - [ ] Replace the `PxStat\Resources\Config\config.global.json` file with the configuration file associate to the relevant environment  and delete the other configuration files that are not relevant
  - [ ] Replace the `server\PxStat\Resources\FirebaseKey.json` file with the configuration file associate to the relevant environment  and delete the other configuration files that are not relevant
  - [ ] Publish the `server` compiled code using **Visual Studio** from the SVN Tag in the relevant environment

  #### Database
  - [ ] Log into the database server and copy the `db` folder from SVN Tag anywhere in the Server.
  - [ ] Run the **PowerShell** script `update.ps1` as Administrator
  - [ ] Follow the instruction against the relevant environment

  #### Migration (optional)
  - [ ] If the upgrade requires any migration to be performed, this is the moment.
  - [ ] Configure and run the relevant migration script following the specific instructions in the Release notes.

  #### Client Code
  - [ ] Delete the source code in the relevant environment
  - [ ] Export the `client` source code from the SVN Tag in the relevant environment
  - [ ] Replace the `config\config.json` file with the configuration file associate to the relevant environment  and delete the other configuration files that are not relevant

### Step 3. Verification
- [ ] Disable the maintenance mode by setting the key `API_JSONRPC_MAINTENANCE` to `FALSE` in the **Web.config** of the published `Live` environment to unfreeze the application.
- [ ] Check each environment is up and running
- [ ] Check the Application version in the page footer is updated as expected

### Step 4. GitHub
- [ ] Delete the content of the `client`, `server`, `db` folder in the GitHub repository
- [ ] Export the content of the `client`, `server`, `db` folder from SVN Tag in the GitHub repository
- [ ] Right-click `TortoiseGit` >> `Check for modifications` against the GitHub repository to list all changes
- [ ] Diff (merge where appropriate) the following **Client** files:
 * `client\config\config.json`
 * `client\index.html` (Pay attention to retain the _white label_ Favicons)
 * `client\Web.config`
- [ ] Diff (merge where appropriate) the following **Server** files:
 * `server\Web.config` 
 * `server\Web.Test.config` 
 * `server\Web.Live.config` 
 * `server\PxStat\Resources\Config\config.global.json`
 * `server\PxStat\Resources\Config\config.server.json`
 * `server\PxStat\Resources\FirebaseKey.json`
 * **N.B.** Double-check the above `Web.*.config` to ensure that all sensitive information have been stripped/anonymised (_i.e. usernames, passwords, IP addresses, etc..._)
- [ ] Strip references to `PxStat.Test` project in the following **Server** files:
 * `server\PxStat\PxStat.sln`
 * `server\PxStat\Properties\AssemblyInfo.cs`
- [ ] Add / Delete any relevant file where appropriate across the `client`, `server`, `db` folder
- [ ] Commit the GitHub changes and list the Issues into the commit message
- [ ] Push the GitHub changes 
 * **N.B.** This operation is irreversible, DO NOT push unless 100% sure of having stripped/anonymised all sensitive information.
- [ ] Create a new **Release** and list all the Issues with the label `tested` against the relevant **Milestone**. 
 * Group the Issues by their type for better visibility: **Enhancement**, **Bug**, **Security Vulnerability** if any are present.
- [ ] Add the label `released` to all the above Issues and mark them as `closed`. 
- [ ] Close the relevant **Milestone** and create the next one.