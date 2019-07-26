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
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library@3.0.0/src/js/api.constant.min.js"></script>

    <!-- API Configuration -->
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library@3.0.0/src/js/api.config.min.js"></script>

    <!-- API Library -->
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library@3.0.0/src/js/api.library.min.js"></script>

    <!-- API Plugin -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library@3.0.0/src/css/api.plugin.min.css">
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library@3.0.0/src/js/api.plugin.min.js"></script>

    <!-- API Plugin - Drag n Drop -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library@3.0.0/src/css/api.plugin.dragndrop.min.css">
    <script src="https://cdn.jsdelivr.net/gh/CSOIreland/Client-API-Library@3.0.0/src/js/api.plugin.dragndrop.min.js"></script>
   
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
		"api": {
			"public": "https://dev-domain.extension/ws/public/api.jsonrpc",
			"private": "https://dev-domain.extension/ws/private/api.jsonrpc"
		},
	},
	...
      }
```

>**Code usage example: `app.config.url.api.private`**

```javascript
api.ajax.jsonrpc.request(app.config.url.api.private, "PxStat.System.Settings.Language_API.Read", { LngIsoCode: null }, "app.create.initiate.callback.readLanguages");
```

>* ####  `Footer` links configuration

```json
      {
	"url": {
		"footer": [
			{
				"text": "Home",
				"href": "https://domain.extension"
			},
			{
				"text": "Contact Us",
				"href": "https://domain.extension/contactus"
			},
			{
				"text": "Privacy",
				"href": "https://domain.extension/privacy"
			},
			{
				"text": "Copyright",
				"href": "https://domain.extension/copyright"
			}
		]
	},
	...
      }
```

>**Code usage example: `app.config.url.footer.length`**

```javascript
    var numLinks = app.config.url.footer.length;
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

>**Code usage example: `app.config.language.iso.code`**

```javascript
   var systemLng = app.config.language.iso.code;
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

>**Code usage example: `app.config.embargo.day`**

```javascript
   app.config.embargo.day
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

>* ####  `datatable` configuration

```json
      {
	"datatable": {
		"separator": {
			"thousand": {
				"ajax": "",
				"display": ","
			},
			"decimal": {
				"ajax": ".",
				"display": "."
			}
		}
	},
	...
      }
```

>**Code usage example: `app.config.mask.datetime.ajax`**

```javascript
   var start = moment(datePicker.startDate).format(app.config.mask.datetime.ajax);
   var end = moment(datePicker.endDate).format(app.config.mask.datetime.ajax);
```

>* ####  `entity` configuration specific for each application menu

```json
      {
	"entity": {
		"data": {
			"datatable": {
				"length": 100,
				"null": ".."
			},
			"threshold": {
				"soft": 1000,
				"hard": 1000000
			},
			"pagination": 10
		},
		"upload": {
			"threshold": {
				"soft": 1048576,
				"hard": 10485760
			},
			"timeout": 3600000
		},
		"build": {
			"threshold": {
				"soft": 1048576,
				"hard": 10485760
			},
			"timeout": 3600000
		},
		"release": {
			"comparison": {
				"threshold": {
					"soft": 1048576
				}
			}
		},
		"analytic": {
			"dateRangePicker": 29
		}
	...
      }
```

>**Code usage example: `app.config.entity.data.pagination`**

```javascript
   var numPages = Math.ceil(filteredResults.length / app.config.entity.data.pagination);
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

>**Code usage example: `app.config.regex.phone.placeholder`**

```javascript
   $("#group-modal-create-group").find("[name = grp-contact-phone]").attr("placeholder", app.config.regex.phone.placeholder);
    $("#group-form-update-group").find("[name = grp-contact-phone]").attr("placeholder", app.config.regex.phone.placeholder);

```

>* ####  `plugin` configuration specific for plugin.

```json
      {
	"plugin": {
		"highcharts": {
			"enabled": true
		},
		"tinymce": {
			"apiURL": "https://cdn.tiny.cloud/1/{0}/tinymce/5/tinymce.min.js",
			"apiKey": ""
		}
	}
	...
      }
```

>**Code usage example: `app.config.plugin.tinymce.apiKey`**

```javascript
   var tinyMce = document.createElement('script');
  tinyMce.src = app.config.plugin.tinymce.apiURL.sprintf(app.config.plugin.tinymce.apiKey);
```