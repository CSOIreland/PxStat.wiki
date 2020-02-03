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
     
>* ####  URL Application
	
	
		"url": {
			"application": "https://data.domain.extension/"
			
		}
	
>* ####  URL API

       
	"url": {
		"api": {
			"public": "https://ws.domain.extension/public/api.jsonrpc",
			"private": "https://ws.domain.extension/private/api.jsonrpc
		}
	}

>* ####  URL Header

       
	"url": {
		
		"header": [
			"logo": {
				"alt": "ORGANISATION NAME",
				"src": "image/logo.png"

			}
		]
	}

>* ####  URL Footer

       
	"url": {
		"footer": {
				"text": "WEBSITE NAME"
				"href": "https://www.domain.extension/"
			}
	}
>* ####  Language ISO

	"language": {
		"iso": {
			"code": "en",
			"name": "English"
		}
	}

>* ####  Embargo Time
         "embargo": {
		"time": "11:00:00"
		
	}
>* ####  Embargo Day
         "embargo": {
		"day": [
			1,
			2,
			3,
			4,
			5
		]
	}
>* ####  Mask Datetime
         "mask": {
		"datetime": {
			"ajax": "YYYY-MM-DDTHH:mm:ss",
			"display": "DD/MM/YYYY HH:mm:ss",
			"file": "YYYYMMDDTHHMMss",
			"dateRangePicker": "DD/MM/YYYY HH:mm",
			"default": "0001-01-01T0:00:00.000Z"
		}
         } 

>* ####  Mask Date
         "mask": {
		"date": {
			"ajax": "YYYY-MM-DD",
			"display": "DD/MM/YYYY"
		}
        }

>* ####  Mask Time
         "mask": {
		"time": {
			"display": "HH:mm:ss"
		}
	}

>* ####  Separator Thousand
         "separator": {
		"thousand": {
			"ajax": "",
			"display": ","
		}
	}
>* ####  Separator Decimal
         "separator": {
		"decimal": {
			"ajax": ".",
			"display": "."
		}
	}
>* ####  Upload Threshold
         "upload": {
		"threshold": {
			"soft": 1048576,
			"hard": 104857600
		}
        }
>* ####  Upload Units Per Second
         "upload": {
		"unitsPerSecond": {
			"read": 250000,
			"validate": 500000,
			"upload": 70000,
			"update": 40000
		}
        }
>* ####  Upload Timeout
         "upload": {
		"timeout": 3600000
	}
>* ####  Regex phone
         "regex": {
		"phone": {
			"pattern": "\\(\\+\\d{1,3}\\)\\s\\d+\\s\\d+\\s\\d+",
			"placeholder": "(+353) 21 452 2253"
		}
	}
>* ####  Entity Data
         "entity": {
		"data": {
			"datatable": {
				"length": 100,
				"null": ".."
			},
			"threshold": {
				"soft": 1000,
				"hard": 1000000
			}
			"pagination": 10
		}
		
	}
	
>* ####  Entity Build
         "entity": {
		"build": {
			"officialStatistics": true,
			"geoJsonLookup": {
				"enabled": true,
				"href": "https://geojson.doamin.extension/"
			}
		}

>* ####  Entity Release
         "entity": {
		"release": {
			"comparison": {
				"threshold": {
					"soft": 1048576
				}
				"differenceClass": "table-danger"
			}
		}
         }
>* ####  Entity Analytic
         "entity": {
		"analytic": {
			"dateRangePicker": 29
		}
	}
>* ####  Plugin Sharethis
         "plugin": {
		"sharethis": {
			"enabled": false,
			"apiURL": "https://platform-api.sharethis.com/js/sharethis.js#property={0}&product=inline-share-buttons",
			"apiKey": ""
		}
	}
>* ####  Plugin Highmaps
         "plugin": {
		
		"highmaps": {
			"featureIdentifier": "AREA_ID",
			"featureName": "AREA_NAME",
			"minColor": "#FFFF00",
			"maxColor": "#990041",
			"useHTML": "true"
		}
		
	}
>* ####  Plugin Tinymce
         "plugin": {
		"tinymce": {
			"apiURL": "https://cdn.tiny.cloud/1/{0}/tinymce/5/tinymce.min.js",
			"apiKey": ""
		}
	}
>* ####  Plugin JSCookie
         "plugin": {
		"jscookie": {
			"path": "/",
			"secure": "true",
			"expires": 365
		}
	}
>* ####  Plugin Datatable
         "plugin": {
		"datatable": {
			"lengthMenu": [
				[
					10,
					25,
					50,
					100,
					-1
				]
				[
					10,
					25,
					50,
					100,
					"All"
				]
			]
			"responsive": true,
			"fixedHeader": true,
			"dom": "fltip",
			"deferRender": true
		}
         }
>* ####  Plugin Cookie Consent
         "plugin": {
		"cookieConsent": {
			"palette": {
				"popup": {
					"background": "#45c1c0",
					"text": "#ffffff"
				}
				"button": {
					"background": "#006f74",
					"text": "#ffffff"
				}
			}
			"position": "top",
			"static": true,
			"content": {}
		}
	}
