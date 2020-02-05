## Checklist for performing a Release
**N.B.** Retain this post as `draft` for future reference.

### Step 1. SVN
- [ ] Merge the Branch into the Trunk
- [ ] Diff (merge where appropriate) the **Client** configuration files `client\config\*.json`
- [ ] Diff (merge where appropriate) the **Server** configuration files in the `server\Web.*.config`
- [ ] Update the **Client** version **X.Y.Z** in the file `client\js/constant/app.constant.js`:
````json
const C_APP_VERSION = "X.Y.Z";
````
- [ ] Update the **Server** version **X.Y.Z** in the file `server\PxStat\Properties\AssemblyInfo.cs`:
````json
[assembly: AssemblyVersion("X.Y.Z")]
[assembly: AssemblyFileVersion("X.Y.Z")]
````
- [ ] Commit any above change into Trunk
- [ ] Create a Tag against the relevant version

### Step 2. Deployment
**N.B.** The following procedure must be repeated for every environment, starting from `UAT` and `Test`. If successful, then proceed with the `Live` one.

  #### Client Code
  - [ ] Delete the source code in the relevant environment
  - [ ] Export the `client` source code from the SVN Trunk in the relevant environment
  - [ ] Replace the `config\config.json` file with the configuration file associate to the relevant environment  and delete the other configuration files that are not relevant

  #### Server Code
  - [ ] Publish the `server` compiled code using **Visual Studio** from the SVN Trunk in the relevant environment

  #### Database
  - [ ] Log into the database server and copy the `db` folder from SVN Trunk anywhere in the Server.
  - [ ] Run the **PowerShell** script `update.ps1` as Administrator
  - [ ] Follow the instruction against the relevant environment

### Step 3. Verification
- [ ] Check each environment is up and running
- [ ] Check the Application version in the page footer is updated as expected

### Step 4. GitHub
- [ ] Delete the content of the `client`, `server`, `db` folder in the GitHub repository
- [ ] Export the content of the `client`, `server`, `db` folder from SVN Trunk in each relevant GitHub repository
- [ ] Diff (merge where appropriate) the following **Client** files:
 * `client\config\config.json`
 * `client\js\constant.js`
 * `client\index.html`
 * `client\Web.config`
- [ ] Diff (merge where appropriate) the following **Server** files:
 * `server\Web.config`
 * `server\static.config`
- [ ] Delete / Add any relevant file where appropriate across the `client`, `server`, `db` folder
- [ ] Commit the GitHub changes and list the Issues into the Comment, followed by a Push
- [ ] Create a new **Release** and list all the Issues with the label `tested` against the relevant Milestone. Group the Issues by their type for better visibility: **Enhancement**, **Bug**, **Security Vulnerability** if any are present

### Step 5. SVN
- [ ] Create a new Tag from Trunk named according to the version.