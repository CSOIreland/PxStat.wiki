[Home](Home) / [Developer](Developer) / [Resources](Client-Code-Configuration)

### 1. PxStat Application **Client Side Configuration**.

`index.html` is the entry page for application (https://domain.name/index.html#)
The file contains entries for Client API Library Java Script listed as below:

* api.constant.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.config.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png) 
* api.library.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.dragndrop.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

More details about Client API Library Java Script at [Client API Library Java Script](https://github.com/CSOIreland/Client-API-Library/wiki/API-Library-JS).


### Configuration sample entries at `index.html`.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-16">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width">

    <!-- API Constant -->
    <script src="https://cdn.cso.ie/client/2.0.0/js/api.constant.js"></script>

    <!-- API Configuration -->
    <script src="https://cdn.cso.ie/client/2.0.0/js/api.config.js"></script>

    <!-- API Library -->
    <script src="https://cdn.cso.ie/client/2.0.0/js/api.library.js"></script>

    <!-- API Plugin -->
    <link rel="stylesheet" href="https://cdn.cso.ie/client/2.0.0/css/api.plugin.css">
    <script src="https://cdn.cso.ie/client/2.0.0/js/api.plugin.js"></script>

    <!-- API Plugin - Drag n Drop -->
    <link rel="stylesheet" href="https://cdn.cso.ie/client/2.0.0/css/api.plugin.dragndrop.css">
    <script src="https://cdn.cso.ie/client/2.0.0/js/api.plugin.dragndrop.js"></script>


    <!-- **************************************************************************** -->
    <!-- Resources - App -->
    <!-- **************************************************************************** -->

    <!-- App CSS -->
    <link rel="stylesheet" href="css/app.bootstrap.guideline.css">
    <link rel="stylesheet" href="css/app.bootstrap.override.css">
    <link rel="stylesheet" href="css/app.library.css">
    <link rel="stylesheet" href="css/app.media.css">

    <!-- App JS -->
    <script src="js/app.constant.js"></script>
    <script src="js/app.config.js"></script>
    <script src="js/app.global.js"></script>
    <script src="js/app.plugin.js"></script>
    <script src="js/app.library.js"></script>
    <script src="js/app.library.user.js"></script>
    <script src="js/app.library.group.js"></script>
</head>

```

### 2. PxStat Application **Server Side Configuration**.
The **Server API Library** Solution need to be compile and use as reference at The PxStat Application C# Solution (PxStat Project). ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

![image](https://user-images.githubusercontent.com/5030226/61854214-88444580-aeb5-11e9-94bf-42170bcd1c5f.png)


More details about Server API Library Installation at [Server API Library Installation](https://github.com/CSOIreland/Server-API-Library/wiki/Server-API-Library-Installation).



