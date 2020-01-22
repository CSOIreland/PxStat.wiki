[Home](Home) / [Update](Update) / [Client Code](Update-Client-code)

### How to update the Client Code to the [Latest Release](https://github.com/CSOIreland/PxStat/releases).

**N.B.** Before doing any update, it is recommended that you take a backup of your code and data.

Updating the Client Code is very straight forward but you must first ensure that your configuration and customization are retained.

Compare the following files and merge any difference against the new downloaded code:

* `\client\config\config.json`
* `\client\Web.config`
* `\client\css\app.bootstrap.guideline.css`
* `\client\css\app.bootstrap.override.css`

Then, simply replace the existing code with the new one.

It is recommended to delete first the old code and then paste the new one in order to avoid forgetting deprecated files in the environment.

If any issue arise, just roll-back the environment using your backup and log an [Issue](https://github.com/CSOIreland/PxStat/issues) describing the problem.

FYI, you can double check the successful update of the Client Code by verifying the Version number at the bottom-right of your application's footer.

![image](https://user-images.githubusercontent.com/53212047/72918813-3a15df00-3d3e-11ea-8a24-8ec12c939574.png)

