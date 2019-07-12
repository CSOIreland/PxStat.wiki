[Home](Home) / [Developer](Developer) / [Application Entity](Client-Application-Entity)

### Presentation Client-Side the `Entity `folder containing list of Client Application (folder). Introduction to The Client Application (folder) structure and code files HTML, CSS, Java Script.

Specific Client Application HTML, CSS, java script code is defined under specific folder under root the `Entity` folder.

### Upload Application - `Upload`folder of `Root` folder - `Entity` (Example)
<details>
<summary>
Upload Application -  <code>Upload</code> folder of <code>Root</code> folder - <code>Entity</code> - Details

</summary>

The "Upload" folder of "Root" folder contains HTML, CSS, java script code for the Upload Application.

- Web browser screen shot

![Data Upload - web](https://user-images.githubusercontent.com/5030226/60430243-bd31e500-9bf4-11e9-9077-d8dc5c16b091.png)

- Folder structure screen shot

![Data Upload - code](https://user-images.githubusercontent.com/5030226/60430251-c15e0280-9bf4-11e9-908a-4949497c3fd5.png)


## 1. The "entity\upload" folder- HTML, CSS, java script code for `Upload` Application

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

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>