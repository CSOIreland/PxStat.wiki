[Home](Home) / [Developer](Developer) / [Application Entity](Client-Application-Entity)

This example is based on the Upload entity located in `/entity/upload`.

The folder contains all the HTML, CSS and JavaScript files required to run the entity as a self contained module.

## /entity/upload


  * `/upload/css`
> - `ccs/upload.css` 

  * `/upload/js`
> - `/js/upload.js`
> - `/js/upload.library.js` 
> - `/js/upload.panel.js`
> - `/js/upload.panel.library.js`
> - `/js/upload.preview.js` 

  - `/upload/index.html` 
  - `/upload/index.panel.html`
  - `/upload/index.preview.html`
   

The `index.html`  is the entry point for the entity. Complex entity can be broken down into logical components i.e. `index.panel.html` or `index.preview.html` for better code management.
Each html file will load it's own resources.

The `$(document).ready`runs in the `.js` file and all namespaced methods are defined in the `.library.js` 

The `.css` file contains any css code that is specific to this entity.














