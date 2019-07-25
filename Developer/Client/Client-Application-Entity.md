[Home](Home) / [Developer](Developer) / [Application Entity](Client-Application-Entity)

This is an example of one of the entities within the `Entity` folder showing the structure of the folder and the files it contains.


Specific Client Application HTML, CSS, java script code is defined under specific folder under root the `Entity` folder.

### Upload Application - `Upload`folder of `Root` folder - `Entity` (Example)
<details>
<summary>
Upload Application -  <code>Upload</code> folder of <code>Root</code> folder - <code>Entity</code> - Details

</summary>

The "Upload" folder of "Root" folder contains HTML, CSS, java script code for the Upload Application


##  The "entity\upload" folder- HTML, CSS, java script code for `Upload` Application

-  `entity\upload\css`
> - `upload.css - the Upload Application specific CSS styling code

  - `entity\upload\js`
> - `entity\upload\js\upload.js` - the Upload Application specific java script `ready document` `upload` code
> - `entity\upload\js\upload.library.js` - the Upload Application specific java script `upload.library` code (Method, functions, variables)
> - `entity\upload\js\upload.panel.js` - the Upload Application specific java script panel `ready document` `upload.panel` code
> - `entity\upload\js\upload.panel.library.js` - the Upload Application specific java script `upload.panel.library` code (Method, functions, variables)
> - `entity\upload\js\upload.preview.js` - the Upload Application specific java script `ready document` `upload.preview` code

  - `entity\upload\index.html` - the Upload Application specific `index` HTML code 
  - `entity\upload\index.panel.html` - the Upload Application specific `index.panel` HTML code - `Allowed File Formats` at Side Panel
  - `entity\upload\index.preview.html` - the Upload Application specific `index.preview` HTML code - Preview file content at modal

The entry Application (`Entity`) page `index.html` load the `upload.js`,  `upload.library.js` and any other required libraries.

The `index.panel.html` HTML code for `Allowed File Formats` at Side panel is loaded via `api.content.load` method at `upload.js`.

```javascript
api.content.load("#panel", "entity/upload/index.panel.html");
```

![Allowed File Formats](https://user-images.githubusercontent.com/5030226/60433059-bf4b7200-9bfb-11e9-8502-432ab479af40.PNG)


The `index.preview.html` HTML code for Preview file content is loaded via `api.content.load` method at `upload.library.js`.

```javascript
api.content.load("#upload-modal-preview .modal-body", "entity/upload/index.preview.html");
```

![upload-modal-preview](https://user-images.githubusercontent.com/5030226/60433056-bce91800-9bfb-11e9-9a1b-4f30e32dfbc3.PNG )

</details>