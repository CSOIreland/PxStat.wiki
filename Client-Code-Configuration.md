[Home](Home) / [Developer](Developer) / [Resources](Client-Code-Configuration)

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

### 2. `/config.json` **configuration** file.

`/config.json` contains default configuration parameters and constants.

**Each Deployment environment have specific version of `config.json` file:**
* `config.json.live`
* `config.json.td`
* `config.json.uat`

### Configuration entries at `/config.json` file.

```json
{
	"url": {
		"api": {
			"public": "https://test-incubator.cso.ie/ws.cso.ie/public/api.jsonrpc",
			"private": "https://test-incubator.cso.ie/ws.cso.ie/private/api.jsonrpc"
		},
		"footer": [
			{
				"text": "CSO.ie",
				"href": "https://www.cso.ie/en/index.html"
			},
			{
				"text": "Contact Us",
				"href": "https://www.cso.ie/en/aboutus/contactus"
			},
			{
				"text": "Privacy",
				"href": "https://www.cso.ie/en/aboutus/lgdp/dataprotectiontransparency/websiteprivacystatement"
			},
			{
				"text": "Copyright",
				"href": "https://www.cso.ie/en/aboutus/whoweare/copyrightpolicy"
			},
			{
				"text": "Freedom of Information",
				"href": "https://www.cso.ie/en/freedomofinformation"
			}
		]
	},
	"language": {
		"iso": {
			"code": "en",
			"value": "English"
		}
	},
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
	"mask": {
		"datetime": {
			"ajax": "YYYY-MM-DDTHH:mm:ss",
			"display": "DD/MM/YYYY HH:mm:ss",
			"file": "YYYYMMDDTHHMMss",
			"dateRangePicker": "DD/MM/YYYY HH:mm"
		},
		"date": {
			"ajax": "YYYY-MM-DD",
			"display": "DD/MM/YYYY"
		},
		"time": {
			"display": "HH:mm:ss"
		}
	},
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
	},
	"regex": {
		"phone": {
			"pattern": "\\(\\+\\d{1,3}\\)\\s\\d+\\s\\d+\\s\\d+",
			"placeholder": "(+353) 21 452 2253"
		}
	},
	"plugin": {
		"highcharts": {
			"enabled": true
		},
		"tinymce": {
			"apiURL": "https://cdn.tiny.cloud/1/{0}/tinymce/5/tinymce.min.js",
			"apiKey": "qmpapzypmzf4friv298i98q3qh2irrqx5d3sz871ceutpzzg"
		}
	}
}
```

### 3. Customization.

  * `/index.html` - title page

  ```html
     <title>data.cso.ie</title>
  ```

* `/index.html` - Icons, Colour

For more detail visit Resources - App Documentation [Resources]()

  ```html
     <title>data.cso.ie</title>
  ```





