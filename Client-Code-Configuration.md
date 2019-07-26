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

`/config.json` contains default configuration parameters and constants.

**Each Deployment environment have specific version of `config.json` file:**
* `config.json.live`
* `config.json.td`
* `config.json.uat`

>* ####  API end point URL configuration

```json
      {
	"url": {
		"api": {
			"public": "https://test-incubator.cso.ie/ws.cso.ie/public/api.jsonrpc",
			"private": "https://test-incubator.cso.ie/ws.cso.ie/private/api.jsonrpc"
		},
	},
	...
      }
```

>* ####  `Footer` configuration

```json
      {
	"url": {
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

  * #### `/index.html` - title page

  ```html
     <title>data.cso.ie</title>
  ```

  * #### `/index.html` - Icons, Colour

   For more detail visit Resources - App Documentation [Resources](Client-Resources)

   Entries example:

  ```html
    <link rel="apple-touch-icon" sizes="57x57" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-57x57.png">
    <link rel="apple-touch-icon" sizes="60x60" href="https://cdn.cso.ie/client/2.0.0/favicon/apple-icon-60x60.png">v
    ...

  ```

  * #### `/index.html` - CSS styling (Change Bootstrap version)
   
   The PxStat application use Bootstrap v4.1.3 with required dependencies. The version can be updated at `/index.html` file 

   ```html
    <!-- Bootstrap https://getbootstrap.com -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js" integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy" crossorigin="anonymous"></script>
    ...
  ```
  
   The PxStat application use copied Client API Library CSS template definition files listed as below:

   * \template\css\app.bootstrap.guideline.css - contains Bootstrap v4.1.3 style definition

   * \template\css\app.bootstrap.override.css - contains Bootstrap override code

   For more detail visit [Client API Library](https://github.com/CSOIreland/Client-API-Library/wiki/API-Library)

   The PxStat application:
   * css\app.bootstrap.guideline.css - contains Bootstrap v4.1.3 style definition
   * css\app.bootstrap.override.css - contains Bootstrap override code

   For more detail visit Resources - App Documentation [Resources](Client-Resources)

   Entries example:

  ```html
    <link rel="stylesheet" href="css/app.bootstrap.guideline.css">
    <link rel="stylesheet" href="css/app.bootstrap.override.css">    ...
  ```

  * #### `/template\header.html` - Change Logo image and Company Name at page header.

  ```html
    <div class="container-fluid">
    <div class="m-3">
        <div class="row align-items-end">
            <div class="col-sm-8">
                <img id="main-logo" class="img-responsive" alt="Central Statistics Office" src="https://cdn.cso.ie/client/2.0.0/img/cso_logo.png"
                />
            </div>
            <div class="col-sm-4">
                <h1 class="text-right align-bottom text-primary">data.cso.ie</h1>
            </div>
        </div>
    </div>
</div>
   ...
  ```

