[Home](Home) / [Developer](Developer) / [Resources](Client-Resources)

### 1. PxStat Application **Client Side Configuration**.

`/index.html` is the entry page for application (https://domain.name/index.html#)
The file contains required `Resources` entries listed as below:

More details about Client API Library Java Script at [Client API Library Java Script](https://github.com/CSOIreland/Client-API-Library/wiki/API-Library-JS).


### `Resources` entries at `/index.html`. ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png) 

```html
[Home](Home) / [Developer](Developer) / [Resources](Client-Resources)

### 1. PxStat Application **Client Side Configuration**.

`/index.html` is the entry page for application (https://domain.name/index.html#)
The file contains required `Resources` entries listed as below:

More details about Client API Library Java Script at [Client API Library Java Script](https://github.com/CSOIreland/Client-API-Library/wiki/API-Library-JS).


### `Resources` entries at `/index.html`. ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png) 

```html

<head>
  
    <!-- **************************************************************************** -->
    <!-- Resources - App --> Icons, Colour
    <!-- **************************************************************************** -->

    <link rel="apple-touch-icon" sizes="57x57" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-57x57.png">
    <link rel="apple-touch-icon" sizes="60x60" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-60x60.png">
    <link rel="apple-touch-icon" sizes="72x72" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-72x72.png">
    <link rel="apple-touch-icon" sizes="76x76" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-76x76.png">
    <link rel="apple-touch-icon" sizes="114x114" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-114x114.png">
    <link rel="apple-touch-icon" sizes="120x120" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-120x120.png">
    <link rel="apple-touch-icon" sizes="144x144" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-144x144.png">
    <link rel="apple-touch-icon" sizes="152x152" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-152x152.png">
    <link rel="apple-touch-icon" sizes="180x180" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-180x180.png">

    <link rel="icon" type="image/png" sizes="192x192" href="https://cdn.cso.ie/client/2.0.0/favicon/android-icon-192x192.png">
    <link rel="icon" type="image/png" sizes="32x32" href="https://cdn.cso.ie/client/2.0.0/favicon/favicon-32x32.png">
    <link rel="icon" type="image/png" sizes="96x96" href="https://cdn.cso.ie/client/2.0.0/favicon/favicon-96x96.png">
    <link rel="icon" type="image/png" sizes="16x16" href="https://cdn.cso.ie/client/2.0.0/favicon/favicon-16x16.png">

    <link rel="manifest" href="https://cdn.cso.ie/client/2.0.0/favicon/manifest.json">

    <meta name="msapplication-TileColor" content="#ffffff">
    <meta name="msapplication-TileImage" content="https://cdn.cso.ie/client/2.0.0/favicon/ms-icon-144x144.png">

    <!-- **************************************************************************** -->
    <!-- Resources - API - Dependency -->
    <!-- **************************************************************************** -->

    <!-- JQuery 3.X - https://jquery.com -->
    <script src="https://code.jquery.com/jquery-3.3.1.min.js" integrity="sha256-FgpCb/KJQlLNfOu91ta32o/NMZxltwRo8QtmkMRdAu8=" crossorigin="anonymous"></script>

    <!-- Cookie Consent plugin by Silktide - http://silktide.com/cookieconsent -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/cookieconsent2/3.0.3/cookieconsent.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/cookieconsent2/3.0.3/cookieconsent.min.js"></script>

    <!-- Bootstrap https://getbootstrap.com -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js" integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy" crossorigin="anonymous"></script>

    <!-- URI.js - https://github.com/medialize/URI.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/URI.js/1.19.1/URI.min.js"></script>

    <!-- **************************************************************************** -->
    <!-- Resources - API - Client API Library -->
    <!-- **************************************************************************** -->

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
    <!-- Resources - App - Dependency -->
    <!-- **************************************************************************** -->

    <!-- TinyMCE - https://www.tiny.cloud/ -->
    <!-- Dynamically loaded within app.plugin.js-->

    <!-- Roboto font -->
    <link href="https://fonts.googleapis.com/css?family=Roboto:100,100i,300,300i,400,400i,500,500i,700,700i,900,900i" rel="stylesheet">

    <!-- Font-awesome -->
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.3.1/css/all.css" integrity="sha384-mzrmE5qonljUremFsqc01SB46JvROS7bZs3IO2EmfFsd15uHvIt+Y8vEf7N7fWAU" crossorigin="anonymous">

    <!-- Datatables - https://datatables.net -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.1.3/css/bootstrap.css" />
    <script src="https://cdn.datatables.net/1.10.18/js/jquery.dataTables.min.js"></script>

    <!-- Datatables Bootstrap - https://datatables.net/examples/styling/bootstrap4 -->
    <link rel="stylesheet" href="https://cdn.datatables.net/1.10.19/css/dataTables.bootstrap4.min.css" />
    <script src="https://cdn.datatables.net/1.10.19/js/dataTables.bootstrap4.min.js"></script>

    <!-- Datatables Buttons - https://datatables.net -->
    <link rel="stylesheet" href="https://cdn.datatables.net/buttons/1.5.1/css/buttons.dataTables.min.css" />
    <script src="https://cdn.datatables.net/buttons/1.5.1/js/dataTables.buttons.min.js"></script>
    <script src="https://cdn.datatables.net/buttons/1.5.1/js/buttons.flash.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.1.3/jszip.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdfmake/0.1.32/pdfmake.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdfmake/0.1.32/vfs_fonts.js"></script>
    <script src="https://cdn.datatables.net/buttons/1.5.1/js/buttons.html5.min.js"></script>
    <script src="https://cdn.datatables.net/buttons/1.5.1/js/buttons.print.min.js"></script>

    <!-- Datatables Responsive - https://datatables.net/extensions/responsive/ -->
    <link rel="stylesheet" href="https://cdn.datatables.net/responsive/2.2.3/css/responsive.dataTables.min.css">
    <script src="https://cdn.datatables.net/responsive/2.2.3/js/dataTables.responsive.min.js"></script>
    <script src="https://cdn.datatables.net/plug-ins/1.10.19/sorting/natural.js"></script>

    <!-- MomentJS - https://momentjs.com -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/moment.js/2.19.1/moment-with-locales.min.js"></script>

    <!-- Datetime for Moment - https://datatables.net/plug-ins/sorting/datetime-moment -->
    <script src="https://cdn.datatables.net/plug-ins/1.10.16/sorting/datetime-moment.js"></script>

    <!-- Bootstable - https://www.jqueryscript.net/table/table-editing-creation-bootstable.html -->
    <script src="js/app.bootstable.js"></script>

    <!-- Editable-table - https://github.com/mindmup/editable-table -->
    <script src="js/app.mindmup.editabletable.js"></script>

    <!-- Date Range Picker - http://www.daterangepicker.com/ -->
    <script src="https://cdn.jsdelivr.net/npm/daterangepicker/daterangepicker.min.js"></script>
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/daterangepicker/daterangepicker.css" />

    <!--Highcharts-->
    <script src="https://code.highcharts.com/highcharts.js"></script>
    <script src="https://code.highcharts.com/modules/series-label.js"></script>
    <script src="https://code.highcharts.com/modules/exporting.js"></script>
    <script src="https://code.highcharts.com/modules/export-data.js"></script>
    <script src="https://code.highcharts.com/maps/modules/map.js"></script>

    <!--Google Charts - https://developers.google.com/chart/-->
    <script src="https://www.gstatic.com/charts/loader.js"></script>

    <!-- JQuery Validate - https://jqueryvalidation.org/ -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.17.0/jquery.validate.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.17.0/additional-methods.min.js"></script>

    <!-- JSON-Stat - https://json-stat.com/ - https://github.com/badosa/JSON-stat -->
    <script src="https://cdn.jsdelivr.net/gh/badosa/JSON-stat@v0.13.3/json-stat.min.js"></script>

    <!--JQuery-CSV - https://github.com/typeiii/jquery-csv-->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-csv/0.8.12/jquery.csv.min.js"></script>

    <!-- Bootstrap Toggle - http://www.bootstraptoggle.com/-->
    <link href="https://gitcdn.github.io/bootstrap-toggle/2.2.2/css/bootstrap-toggle.min.css" rel="stylesheet">
    <script src="https://gitcdn.github.io/bootstrap-toggle/2.2.2/js/bootstrap-toggle.min.js"></script>

    <!-- Bootstrap Pagination - https://github.com/josecebe/twbs-pagination -->
    <script src="js/app.twbs-pagination.min.js"></script>

    <!-- ClipboardJS - https://clipboardjs.com/ -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/clipboard.js/2.0.0/clipboard.min.js"></script>

    <!-- Select2 - https://select2.org/-->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/select2/4.0.6-rc.0/css/select2.min.css" rel="stylesheet" />
    <script src="https://cdnjs.cloudflare.com/ajax/libs/select2/4.0.6-rc.0/js/select2.min.js"></script>

    <!-- xBBcode - https://www.npmjs.com/package/xbbcode-parser/ -->
    <link rel="stylesheet" href="css/app.xbbcode.css">
    <script src="js/app.xbbcode.js"></script>

    <!-- PrismJS 1.16.0 - https://prismjs.com/download.html#themes=prism&languages=http+json+pcaxis&plugins=line-numbers -->
    <link rel="stylesheet" href="css/app.prism.css">
    <link rel="stylesheet" href="css/app.prism.override.css">
    <script src="js/app.prism.js"></script>

    <!-- **************************************************************************** -->
    <!-- Resources - App - App CSS -->
    <!-- **************************************************************************** -->

    <!-- App CSS -->
    <link rel="stylesheet" href="css/app.bootstrap.guideline.css">
    <link rel="stylesheet" href="css/app.bootstrap.override.css">
    <link rel="stylesheet" href="css/app.library.css">
    <link rel="stylesheet" href="css/app.media.css">

    <!-- **************************************************************************** -->
    <!-- Resources - App - App JS -->
    <!-- **************************************************************************** -->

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



