[Home](Home) / [Developer](Developer) / [Configuration](Client-Configuration)

### PxStat Application **Client Side Configuration**.
 
`index.html` is the entry page for application (https://domain.name/index.html#)
The file contains all necessary HTML setting and external java script libraries (CDN), CSS, icons,fonts, Client-Side Applications constants, configurations and libraries. 

### Configuration sample entries at `index.html`.

```java script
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
