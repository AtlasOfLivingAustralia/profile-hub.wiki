Profiles is using CKEditor, wrapped in an AngularJS directive.

CKEditor ([website](http://ckeditor.com/)) supports a lot of different plugins.

The version we are using is based on the _Basic_ version, with a few useful plugins added in order to keep it as small as possible.

### To update CKEditor

1. Go to the [CKEditor Builder](http://ckeditor.com/builder) page
1. Click the ```upload build-config.js``` button
1. Find the ```[projects dir]/profile-hub/web-app/thirdparty/ckeditor/build-config.js``` file. This contains the config we are using
1. Add/remove additional plugins or languages using the controls on the UI
1. Download the zip file
1. Unpack the zip file and replace the contents of ```[projects dir]/profile-hub/web-app/thirdparty/ckeditor/``` 
1. Update the config in ```profiles.js``` as necessary
1. Remove the directory ```[projects dir]/profile-hub/web-app/thirdparty/ckeditor/samples```.

### To add a custom plugin

_Do not put custom plugins in the thirdparty/ckeditor directory - they will easily be deleted when CKEditor is updated. Put them in ```js/ckeditor``` (the js directory contains only our custom js)._

1. Create a new directory in ```[projects dir]/profile-hub/web-app/js/ckeditor/plugins``` with the name of your plugin.
1. Add a ```plugin.js``` file
1. Register the plugin in the plugin.js file using ```CKEDITOR.plugins.add('alaToolbar', {
    init: function (editor) {...}```
1. Update ```profiles.js``` and add a line like this ```    CKEDITOR.plugins.addExternal('<plugin>', config.contextPath + '/static/js/ckeditor/plugins/<plugin>/');```