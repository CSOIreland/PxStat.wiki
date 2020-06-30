[Home](Home) / [Configuration](Configuration) / [Client Code](Client-Code-Configuration)

### `/index.html` **Configuration** file.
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

### `/config.json` **configuration** file.

`/config.json` contains development (debug) configuration parameters and constants.

**Each Deployment environment have specific version of `config.json` file:**
* `config.json.test`
* `config.json.uat`
* `config.json.live`

###  URL 
* `url.application`
The base URL of the application with trailing slash

```json
	"url": {
		"application": "https://dev-data.cso.ie/"
	}
```

* `url.api.public`
The public API endpoints used for Ajax-JSON-RPC requests used for anonymous authentication.
* `url.api.private`
The private API endpoints used for Ajax-JSON-RPC requests used for windows authentication.
```json
"url": {
		"api": {
			"public": "https://ws.domain.extension/public/api.jsonrpc",
			"private": "https://ws.domain.extension/private/api.jsonrpc"
		}
	}
```

* `url.header.logo.alt`
The alternative text attached to the header logo.
* `url.header.logo.src`
The path to the image file used in the header.

```json
"url": {
		"header": {
			"logo": {
				"alt": "ORGANISATION NAME",
				"src": "image/logo.png"
			}
		}
	}
```

* `url.footer
An array of objects used as links in the footer.
* `url.footer.text`
The text to be displayed in the link.
* `url.footer.href`
The URL of the page the link goes to.
```json
"url": {
		
			"footer": [
			{
				"text": "WEBSITE NAME",
				"href": "https://www.domain.extension/"
			}
		]
	}
```
###  Language
* `language.iso`
The default client side language.
* `language.iso.code`
ISO code of default language.
* `language.iso.name`
Name of default language.
```json
"language": {
		"iso": {
			"code": "en",
			"name": "English"
		}
	}
```
###  Embargo 
* `embargo.time`
The time of day to set as the publish time of embargo releases.
```json
"embargo": {
		"time": "11:00:00"
	}
```
* `embargo.day`
An array of days of the week by number (Monday=1) to allow publishing of embargo releases.
```json
"embargo": {
		"day": [
			1,
			2,
			3,
			4,
			5
		]
	}
```
###  Mask 
* `Mask.datetime`
How to format datetimes.
* `Mask.datetime.ajax`
Datatime format used in Ajax-JSON-RPC requests.
* `Mask.datetime.display`
Datatime format used for display in the browser.
* `Mask.datetime.file`
Datatime format used for download file names.
* `Mask.daterangepicker`
Datatime format used in the date range picker.

```json
"mask": {
		"datetime": {
			"ajax": "YYYY-MM-DDTHH:mm:ss",
			"display": "DD/MM/YYYY HH:mm:ss",
			"file": "YYYYMMDDTHHMMss",
			"dateRangePicker": "DD/MM/YYYY HH:mm",
		}
	}
```

* `Mask.date`
* `Mask.date`
Date format used in Ajax-JSON-RPC requests.
How to format dates.
* `Mask.date.ajax`
Date format used in Ajax-JSON-RPC requests.
* `Mask.date.display`
Date format used for display in the browser.
```json
"mask": {
		"date": {
			"ajax": "YYYY-MM-DD",
			"display": "DD/MM/YYYY"
		}
	}
```
* `Mask.time`
How to format times.
* `Mask.time.display`
Date format used for display in the browser.
```json
"mask": {
		"time": {
			"display": "HH:mm:ss"
		}
	}
```
###  Separator 

* `separator.thousand.display`
Thousand separator used for display on browser.

```json
"separator": {
		"thousand": {
			"display": ","
		}
	}
```

* `separator.decimal.display`
Decimal separator used for display on browser.
```json
"separator": {
		"decimal": {
			"display": "."
		}
	}
```
###  Upload 
* `Upload.treshold: Limits on upload file sizes.`
* `Upload.treshold.soft: Filesize threshold that will display warning alert to user before upload.`
* `Upload.treshold.hard: Filesize threshold that will prevent user to upload.`

```json
"upload": {
		"threshold": {
			"soft": 1048576,
			"hard": 104857600
		}
	}
```
* `Upload.UnitsPerSeconds: Settings for estimating upload progress bar in units per second.`
* `Upload.UnitsPerSeconds.read: Estimate for server read speed.`
* `Upload.UnitsPerSeconds.validate: Estimate for server validation speed.`
* `Upload.UnitsPerSeconds.upload: Estimate for server upload speed.`
* `Upload.UnitsPerSeconds.update: Estimate for server uupdate speed.`
```json
"upload": {
		"unitsPerSecond": {
			"read": 250000,
			"validate": 500000,
			"upload": 70000,
			"update": 40000
		}
	}
```
* `Upload.Timeout: Time in milliseconds to abort upload request.`
```json
"upload": {
		"timeout": 3600000
	}
```
###  Regex 
* `Regex.phone.pattern: Regex of local phone pattern to validate phone numbers against.`
* `Regex.phone.Placeholder: Placeholder to display as an example of a valid phone number.`


```json
"regex": {
		"phone": {
			"pattern": "\\(\\+\\d{1,3}\\)\\s\\d+\\s\\d+\\s\\d+",
			"placeholder": "(+353) 21 452 2253"
		}
	}
```
###  Entity 
* `Entity.data.datatable: Datatable settings for data entity.`
* `Entity.data.datatable.length: Default length of datatable.`
* `Entity.data.datatable.null: What string to display in datatable when value is null.`

* `Entity.data.threshold: Threshold for displaying data results.`
* `Entity.data.threshold.soft: Number of records before warning is displayed when viewing data.`
* `Entity.data.threshold.hard: Number of records before viewing data is not allowed.`

* `Entity.data.pagination: Number of search result to display per page.`

```json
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
		}
	}
```

* `Entity.build.officialstatistics: Default setting for official statistics in create.`

* `Entity.build.geojsonlookup: Setting for searching for geoJSON files to include in px files.`
* `Entity.build.geojsonlookup.enabled: Whether to include geoJSON lookup or not.`
* `Entity.build.geojsonlookup.href: URL of geoJSON lookup resource.`

```json
"entity": {
		"build": {
			"officialStatistics": true,
			"geoJsonLookup": {
				"enabled": true,
				"href": "https://geojson.doamin.extension/"
			}
		}
		
		
```
* `Entity.release.comparison.threshold.soft: Threshold before warning user about size of comparison.`
* `Entity.release.comparison.differentclass: Bootstrap class to highlight differences in comparison report.`

```json
 "entity": {
		
		"release": {
			"comparison": {
				"threshold": {
					"soft": 1048576
				},
				"differenceClass": "table-danger"
			}
		}
		
		}
			
```
* `Entity.Analytics.datarangepicker: Default date from date in number of days previous for data range picker.`
```json
"entity": {
		
		"analytic": {
			"dateRangePicker": 29
		}
	}
```
###  Plugin
* `Plugin.sharethis: Setting for share this plugin.`
* `Plugin.sharethis.enabled: Whether or not to enable sharethis.`
* `Plugin.sharethis.apiURL: URL to sharethis library with api key replaced with (0).`
* `Plugin.sharethis.apiKey: Your unique sharethis api key.`

```json
"plugin": {
		"sharethis": {
			"enabled": false,
			"apiURL": "https://platform-api.sharethis.com/js/sharethis.js#property={0}&product=inline-share-buttons",
			"apiKey": ""
		}
}
```
* `Plugin.highcharts: The default option for rendering highcharts.`
```json
"plugin": {
		"highcharts": {
			"enabled": true
		}	
}
```
* `Plugin.highmaps: The default option for rendering highmaps.`
```json
"plugin": {
		"highmaps": {
			"featureIdentifier": "AREA_ID",
			"featureName": "AREA_NAME",
			"minColor": "#FFFF00",
			"maxColor": "#990041",
			"useHTML": "true"
		}	
}
```
* `Plugin.tinymce: The default option for initiating the tinymce text editor.`
```json
"plugin": {
		"tinymce": {
			"apiURL": "https://cdn.tiny.cloud/1/{0}/tinymce/5/tinymce.min.js",
			"apiKey": ""
		}
}
```
* `Plugin.jscookie: The default settings for the jscookie plugin.`
```json
"plugin": {
		"jscookie": {
			"path": "/",
			"secure": "true",
			"expires": 365
		}
}
```
* `Plugin.datatable: Default datatable options that all datatables inherit.  Can be overwritten by local options when initiating datatable.`
```json
"plugin": {
		"datatable": {
			"lengthMenu": [
				[
					10,
					25,
					50,
					100,
					-1
				],
				[
					10,
					25,
					50,
					100,
					"All"
				]
			],
			"responsive": true,
			"fixedHeader": true,
			"dom": "fltip",
			"deferRender": true
		}
}
```
* `Plugin.cookieConsent: Default settings for Cookie Consent options.`
```json
"plugin": {
		"cookieConsent": {
			"palette": {
				"popup": {
					"background": "#45c1c0",
					"text": "#ffffff"
				},
				"button": {
					"background": "#006f74",
					"text": "#ffffff"
				}
			},
			"position": "top",
			"static": true,
			"content": {}
		}
	}
}
```