Profiles is using CKEditor, wrapped in an AngularJS directive.

CKEditor ([website](http://ckeditor.com/)) supports a lot of different plugins.
## CKEditor 5 (version 2.5 and above)
The version we are using is based on the Classic version, with a few useful plugins added in order to keep it as small as possible.

### To update CKEditor

1. Go to the [CKEditor Builder](https://ckeditor.com/ckeditor-5/online-builder/) page
1. Click the ```classic``` button
1. Add the plugins selected in ```[projects dir]/profile-hub/grails-app/assets/thirdparty/ckeditor5/src/ckeditor.js``` file using the online interface. This contains the built in plugins we are using. It also contains custom plugins. Make sure they are not added. Click Next.
1. Choose the toolbar items and arrange them. Click next.
1. Add/remove the languages using the controls on the UI
1. Download the zip file
1. Unpack the zip file and replace the contents of ```[projects dir]/profile-hub/grails-app/assets/thirdparty/ckeditor5/``` 
1. Asset pipeline requires CKEditor to be in ES5. Therefore we need to transpile the code using babeljs. Install the following dependencies ```npm install --save babel-loader @babel/core @babel/preset-env regenerator-runtime```.
1. Modify ```[projects dir]/profile-hub/grails-app/assets/thirdparty/ckeditor5/webpack.config.js``` to include the following in ```module.exports.module.rules``` path. See Note 1.
1. Add the following code to ```[projects dir]/profile-hub/grails-app/assets/thirdparty/ckeditor5/webpack.config.js``` in path ```module.export.entry```. See Note 2.
1. Run webpack ```npx webpack```. Build file should be found in ```build``` directory.
1. Update ```build/ckeditor.js``` file by converting ```const``` keyword to ```var``` keyword. This part of code is inserted as string and escapes the transpiling process.
1. More information on ES5 conversion can be [found here](https://ckeditor.com/docs/ckeditor5/latest/builds/guides/integration/advanced-setup.html#option-building-to-es5-target).
1. More information to extract css to a file can be [found here](https://ckeditor.com/docs/ckeditor5/latest/builds/guides/integration/advanced-setup.html#option-extracting-css). Note class `ck-content` has to be added to apply the style on a page. 

```
{
				test: /\.js$/,
				use: [
					{
						loader: 'babel-loader',
						options: {
							presets: [ require( '@babel/preset-env' ) ]
						}
					}
				]
			}
```
**Note 1**

```
require.resolve( 'regenerator-runtime/runtime.js' )
```
**Note 2**

### To add a custom plugin

_Do not put custom plugins in the thirdparty/ckeditor directory - they will easily be deleted when CKEditor is updated. Put them in ```javascript/ckeditor/plugins``` (the javascript directory contains only our custom js)._

1. Install ckeditor built in plugins from npm. Change directory to ```[projects dir]/profile-hub/grails-app/assets/thirdparty/ckeditor5/```. Then, ```npm install```.
1. Create a new file in ```[projects dir]/profile-hub/web-app/javascript/ckeditor/plugins``` with the name of your plugin. See ```InsertImage.js``` for example.
1. Register the plugin in the ```[projects dir]/profile-hub/grails-app/assets/thirdparty/ckeditor5/src/ckeditor.js``` file. See note 3 below.
1. Run webpack ```npx webpack```. Build file should be found in ```build``` directory.
1. Update ```build/ckeditor.js``` file by converting ```const``` keyword to ```var``` keyword. This part of code is inserted as string and escapes the transpiling process.

```
import InsertImage from '../../../javascripts/ckeditor/plugins/insertimage.js'
class Editor extends ClassicEditor {}

Editor.builtinPlugins = [
	Bold,
        ...
	InsertImage
];

export default Editor;

```
**Note 3**

## CKEditor 4 (version 2.4.1 and below)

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
1. Register the plugin in the plugin.js file using ```CKEDITOR.plugins.add('alaToolbar', {    init: function (editor) {...}```
1. Update ```profiles.js``` and add a line like this ```    CKEDITOR.plugins.addExternal('<plugin>', config.contextPath + '/static/js/ckeditor/plugins/<plugin>/');```