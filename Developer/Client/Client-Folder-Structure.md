[Home](Home) / [Developer](Developer) / [Folder Structure](Client-Folder-Structure)

### Walk through PxStat Application **Client Side folders**, code files list, include configuration and examples.

Client-Side applications contains folder:

1. ### Root folder files
<details>
<summary>
Root folder files - Details
</summary>

   
![rootfolder](https://user-images.githubusercontent.com/5030226/60425855-565bfe00-9beb-11e9-9276-b6888dcfc3c7.PNG)

1.1. `index.html` main entry for application (https://domain.name/index.html#)
>The file contains all necessary HTML setting and loading required external java script libraries (CDN), CSS, icons, >fonts, Client-Side Applications constants, configurations and libraries. The file contains main HTML structure of Client->Side Applications and loading java script code: `index.js`.

![Client-Side Main](https://user-images.githubusercontent.com/5030226/60424790-ffedc000-9be8-11e9-9572-dc8c95c00390.png)

1.2 `index.js`
Contains code run after document ready (laded) `index.html`.

> The code loading applications HTML files: 
-	Navigation Menu (`navigation.html`),
-	Header (`header.html`),
-	Footer (`footer.html`),
-	Spinner, Modals, alerts etc,
-	Load default Navigation Menu “Data” ("entity/data/", "#nav-link-data")
>
```java script
// Default entity on page load
  api.content.goTo("entity/data/", "#nav-link-data");
```

1.3 `config.json`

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

Each Deployment environment have specific `config.json` file: 
- `config.json.live`
- `config.json.td`
- `config.json.uat`

</details>


***


2. ### Root folder - Template Folder 
<details>
<summary>
Root folder - Template Folder - Details
</summary>

The template folder contains HTML, CSS, java script template files loaded at application start (`index.js`). 


![TemplateFolder](https://user-images.githubusercontent.com/5030226/60426214-1f3a1c80-9bec-11e9-9a7b-15582573cb20.png)

* `template\footer.html` - footer html markup
* `template\header.html` - header html markup
* `template\modal.group.html` - modal.group html markup
* `template\modal.html` - modal html markup
* `template\modal.user.html` - modal.user html markup
* `template\navigation.html` - navigation html markup
* `template\css folder` - definition CSS styling for HTML temnplates
> - `template\css\navigation.css`
> - `template\css\footer.css`
> - `template\css\header.css`
* template\js folder - definition java script code for HTML templates
> - `template\js\navigation.library.js`
> - `template\js\entity.js`
> - `template\js\footer.js`
> - `template\js\header.js`
> - `template\js\navigation.js`

</details>

***

3. ### Root folder - css Folder 
<details>
<summary>
Root folder - css Folder - Details
</summary>

The template folder contains CSS styling definitions for Application and specific java script libraries.

![Root folder - css Folder](https://user-images.githubusercontent.com/5030226/60427828-6aa1fa00-9bef-11e9-9e0f-d8c36e9c4d01.PNG)

* `css\app.bootstrap.guideline.css` - `bootstrap` base styling definition 
* `css\app.bootstrap.override.css` - specific override `bootstrap` base styling definition 
* `css\app.library.css` - Application library specific styling definition 
* `css\app.media.css` - Application `media` library specific styling definition 
* `css\app.prism.css` - Application `prism` base library specific styling definition 
* `css\app.prism.override.css` - Application override `prism` library specific styling definition  
* `css\app.xbbcode.css` - Application `xbbcode` library specific styling definition 

</details>

<hr>

4. ### Root folder - js Folder 
<details>
<summary>
Root folder - css Folder - Details
</summary>

The template folder contains java script code for Specific Application and specific 3rd Party libraries.

![Root folder - js Folder](https://user-images.githubusercontent.com/5030226/60428000-d08e8180-9bef-11e9-852b-681f854bf581.PNG)

- `js\app.bootstable.js` - java script code for Specific `bootstable` library
- `js\app.config.js` - java script code for Specific Application `config` (Load config.json file)
- `js\app.constant.js` - java script code for Specific Application `constant` (Definitions of constant)
- `js\app.global.js` - java script code for Specific Application - `DEPRECATED`
- `js\app.library.group.js` - java script code for Specific Application `group` shared library
- `js\app.library.js` - java script code for Specific Application shared `library`
- `js\app.library.user.js`- java script code for Specific Application `user`shared library
- `js\app.mindmup.editabletable.js` - java script code for Specific `mindmup.editabletable` library
- `js\app.plugin.js` - java script code for Specific `plugin` library
- `js\app.prism.js` - java script code for Specific `prism` library
- `js\app.twbs-pagination.min.js` - java script code for Specific `twbs-pagination`library
- `js\app.xbbcode.js` - java script code for Specific `xbbcode` library

</details>

<hr>

5. ### Root folder - `Entity` Folder 
<details>
<summary>
Root folder - <code>Entity</code> Folder - Details
</summary>

The `entity` folder contains HTML, CSS, java script code for Specific Applications.

 - `entity\build` - HTML, CSS, java script code for `Build` Application
 - `entity\configuration` - HTML, CSS, java script code for `Configuration` Application
 - `entity\data` - HTML, CSS, java script code for `Data` Application
 - `entity\developer` - HTML, CSS, java script code for `Developer` Application
 - `entity\keyword` - HTML, CSS, java script code for `Keyword` Application
 - `entity\manage` - HTML, CSS, java script code for `Manage` Application
 - `entity\release` - HTML, CSS, java script code for `Release` Application
 - `entity\upload` - HTML, CSS, java script code for `Upload` Application

Example the `Upload `Application: 
- Web browser screen shot

![Data Upload - web](https://user-images.githubusercontent.com/5030226/60430243-bd31e500-9bf4-11e9-9077-d8dc5c16b091.png)

- Folder structure screen shot

![Data Upload - code](https://user-images.githubusercontent.com/5030226/60430251-c15e0280-9bf4-11e9-908a-4949497c3fd5.png)

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>