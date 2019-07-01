### Client Folder Structure

Client-Side applications contains folder:
1. #### Root folder files
   
![rootfolder](https://user-images.githubusercontent.com/5030226/60425855-565bfe00-9beb-11e9-9276-b6888dcfc3c7.PNG)

1.1. "index.html" main entry for application (https://domain.name/index.html#)
>The file contains all necessary HTML setting and loading required external java script libraries (CDN), CSS, icons, >fonts, Client-Side Applications constants, configurations and libraries. The file contains main HTML structure of Client->Side Applications and loading java script code: “index.js”.

![Client-Side Main](https://user-images.githubusercontent.com/5030226/60424790-ffedc000-9be8-11e9-9572-dc8c95c00390.png)

1.2 “index.js”
Contains code run after document ready (laded) "index.html".

>The code loading applications HTML files: 
>-	Navigation Menu (“navigation.html”),
>-	Header (“header.html”),
>-	Footer (“footer.html”),
>-	Spinner, Modals, alerts etc,
>-	Load default Navigation Menu “Data” ("entity/data/", "#nav-link-data")

1.3 “config.json”

Contains Client-Side applications default configuration parameters and constants.


Example:
- Default System Language: `language.iso.code`
```json
"language": {
		"iso": {
			"code": "en",
			"value": "English"
		}
	},
```
- Default System Date Display: `mask.datatime.display`
```json
"mask": {
		"datatime": {
			"ajax": "YYYY-MM-DDTHH:mm:ss",
			"display": "DD/MM/YYYY HH:mm:ss",
			"file": "YYYYMMDDTHHMMss",
			"dateRangePicker": "DD/MM/YYYY HH:mm"
		}	
	},
```

Each Deployment environment have specific config.json file: 
- "config.json.live"
- "config.json.td"
- "config.json.uat"

1. #### Root folder - template folder

The template folder



<hr>

<p align="right">
<a href="#read">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>