Welcome to the js_mobile_framework wiki!


# Usage
1. Put your HTML templates inside 'views' folder.
2. Add data-page-name attribute to root HTML element (example: '<div data-page-name="home">')
3. data-page-name is used to dynamically load controller for that HTML template
4. Make sure that your controller is inside 'controllers' folder and that its file name is the same as the data-page-name attribute value (example: 'home.js')
5. Make sure to use same naming convention inside your JS controller (example: 'VL.controllers.home') 

## If your HTML template is inside another folder
Like 'views/static'
1. data-page-name should be simple (example: '<div data-page-name="childPage">')
2. JS controller should be put in same folder structure like view (example: controllers/static/childPage.js)
3. Make sure to use next naming convention in this case: nameOfTheFolder_nameOfJsFile (example: 'VL.namespace('VL.controllers.static_childPage');')


## Concerns
1. After removing jQuery, framework is using native JS for Custom Events and dispatching. Probably this will not work in IE 9 and 10.