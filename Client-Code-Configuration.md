[Home](Home) / [Configuration](Configuration) / [Client Code](Client-Code-Configuration)

### 1. `/index.html` **Configuration** file.
`/index.html` is the entry page for application (https://domain.name/index.html#)
The file contains entries for Client API Library Java Script listed as below:

* api.constant.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.config.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png) 
* api.library.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)
* api.plugin.dragndrop.js ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

More details about Client API Library Java Script at [Client API Library Java Script](https://github.com/CSOIreland/Client-API-Library/wiki/API-Library-JS).

### Configuration entries at `/index.html` file.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <!-- API Constant -->
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library/src/js/api.constant.min.js"></script>

    <!-- API Configuration -->
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library/src/js/api.config.min.js"></script>

    <!-- API Library -->
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library/src/js/api.library.min.js"></script>

    <!-- API Plugin -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library/src/css/api.plugin.min.css">
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library/src/js/api.plugin.min.js"></script>

    <!-- API Plugin - Drag n Drop -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library/src/css/api.plugin.dragndrop.min.css">
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library/src/js/api.plugin.dragndrop.min.js"></script>
   
</head>

```

### 2. `/config.json` **configuration** file.

`/config.json` contains development (debug) configuration parameters and constants.

**Each Deployment environment have specific version of `config.json` file:**
* `config.json.test`
* `config.json.uat`
* `config.json.live`

>* ####  API end point URL configuration

```json

{
	"url": {
		"Title": [
			{
				"text": "title",
				"href": "https://data.domain.extension"
			},


      {
	"url": {
                "application": "https://data.domain.extension/",
		"api": {
			"public": "https://ws.domain.extension/public/api.jsonrpc",
			"private": "https://ws.domain.extension/private/api.jsonrpc"
		},
	},
	...
      }
```
>* ####  `Header` links configuration

```json
      {
	"url": {
		"header": [
			{
				"alt": "ORGANISATION NAME",
				"src": "image/logo.png"
			},
                },
	        ...
              }
```

>* ####  `Footer` links configuration

```json
      {
	"url": {
		"footer": [
			{
				"text": "WEBSITE NAME",
				"href": "https://www.domain.extension"
			},
			
		]
	},
	...
      }
```

>* ####  `System language` configuration

```json
      {
	"language": {
		"iso": {
			"code": "en",
			"value": "English"
		}
	},
	...
      }
```


>* ####  `embargo` configuration time and day of the week

```json
      {
	"embargo": {
		"time": "11:00:00",
		"day": [
			1,
			2,
			3,
			4,
			5
		]
	},
	...
      }
```

>* ####  `mask` configuration datetime/date mask for AJAX call, display, file, dateRangePicker and default

```json
      {
	"mask": {
		"datetime": {
			"ajax": "YYYY-MM-DDTHH:mm:ss",
			"display": "DD/MM/YYYY HH:mm:ss",
			"file": "YYYYMMDDTHHMMss",
			"dateRangePicker": "DD/MM/YYYY HH:mm",
			"default": "0001-01-01T0:00:00.000Z"
		},
		"date": {
			"ajax": "YYYY-MM-DD",
			"display": "DD/MM/YYYY"
		},
		"time": {
			"display": "HH:mm:ss"
		}
	...
      }
```

>* ####  `build` configuration specific for each application menu

```json
      {
	"url": {
		"build": [
                        {
				
				"href": "https://geojson.domain.extension"
			},
			
		}
	...
      }
```

>* ####  `regex` configuration for regular expression validation input fields and sanitize.

```json
      {
	"regex": {
		"phone": {
			"pattern": "\\(\\+\\d{1,3}\\)\\s\\d+\\s\\d+\\s\\d+",
			"placeholder": "(+353) 21 452 2253"
		}
	},
	...
      }
```

>* ####  `plugin` configuration specific for plugin.

```json
      {
	"plugin": {
		"sharethis": {
			"enabled": false
                        "apiURL": ""https://platform-api.sharethis.com/js/sharethis.js#property={0}&product=inline-share-buttons"
		},
		"tinymce": {
			"apiURL": "https://cdn.tiny.cloud/1/{0}/tinymce/5/tinymce.min.js",
			"apiKey": ""
		}
	}
	...
      }
```

