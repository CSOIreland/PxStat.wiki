[Home](Home) / [Developer](Developer) / [Resources](Client-Code-Configuration)

### 1. PxStat Application **Client Side Configuration**.

`/index.html` is the entry page for application (https://domain.name/index.html#)
The file contains entries for Client API Library Java Script listed as below:

* api.constant.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.config.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png) 
* api.library.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.dragndrop.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)


More details about Client API Library Java Script at [Client API Library Java Script](https://github.com/CSOIreland/Client-API-Library/wiki/API-Library-JS).


### Configuration sample entries at `/index.html`.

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
   
</head>

```



