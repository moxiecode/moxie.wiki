# FileInput(options)
_Defined at: [src/javascript/core/FileAPI.js:521](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L521)_


Provides a convenient way to create cross-browser file-picker. Generates file selection dialog on click,
converts selected files to o.File objects, to be used in conjunction with _o.Image_, preloaded in memory
with _o.FileReader_ or uploaded to a server through _o.XMLHttpRequest_.

__Arguments__

* **options** _(Object/String)_ If options has typeof string, argument is considered as options.browse_button
	* **browse_button** _(String/DOMElement)_ DOM Element to turn into file picker
	* **[accept]** _(Array)_ Array of mime types to accept. By default accepts all
	* **[file='file']** _(String)_ Name of the file field (not the filename)
	* **[multiple=false]** _(Boolean)_ Enable selection of multiple files
	* **[container]** _(String/DOMElement)_ DOM Element to use as acontainer for file-picker. Defaults to parentNode for options.browse_button
	* **[required_caps]** _(Object/String)_ Set of required capabilities, that chosen runtime must support

__Examples__

```html 
	<div id="container">
		<a id="file-picker" href="javascript:;">Browse...</a>
	</div>

	<script>
		var fileInput = new o.FileInput({
			browse_button: 'file-picker', // or document.getElementById('file-picker')
			container: 'container'
			accept: [
				{title: "Image files", extensions: "jpg,gif,png"} // accept only images
			],
			multiple: true // allow multiple file selection
		});

		fileInput.onchange = function(e) {
			// do something to files array
			console.info(e.target.files); // or this.files or fileInput.files
		};

		fileInput.init(); // initialize
	</script>
```

## Properties

* [files](#files)

## Methods

* [init](#init)
* [disable](#disable)

## Events

* [ready](#ready)
* [change](#change)
* [mouseenter](#mouseenter)
* [mouseleave](#mouseleave)
* [mousedown](#mousedown)
* [mouseup](#mouseup)

## Properties

<a name="files" />
### files
_Defined at: [src/javascript/core/FileAPI.js:680](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L680)_


Array of selected o.File objects

---------------------------------------


## Methods

<a name="init" />
### init
_Defined at: [src/javascript/core/FileAPI.js:689](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L689)_


Initializes the file-picker, connects it to runtime and dispatches event ready when done.

---------------------------------------

<a name="disable" />
### disable([state=true])
_Defined at: [src/javascript/core/FileAPI.js:742](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L742)_


Disables file-picker element, so that it doesn't react to mouse clicks.

__Arguments__

* **[state=true]** _(Boolean)_ Disable component if - true, enable if - false

---------------------------------------


## Events

<a name="ready" />
### ready
_Defined at: [src/javascript/core/FileAPI.js:561](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L561)_


Dispatched when runtime is connected and file-picker is ready to be used.

---------------------------------------

<a name="change" />
### change
_Defined at: [src/javascript/core/FileAPI.js:569](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L569)_


Dispatched when selection of files in the dialog is complete.

---------------------------------------

<a name="mouseenter" />
### mouseenter
_Defined at: [src/javascript/core/FileAPI.js:579](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L579)_


Dispatched when mouse cursor enters file-picker area. Can be used to style element
accordingly.

---------------------------------------

<a name="mouseleave" />
### mouseleave
_Defined at: [src/javascript/core/FileAPI.js:588](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L588)_


Dispatched when mouse cursor leaves file-picker area. Can be used to style element
accordingly.

---------------------------------------

<a name="mousedown" />
### mousedown
_Defined at: [src/javascript/core/FileAPI.js:597](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L597)_


Dispatched when functional mouse button is pressed on top of file-picker area.

---------------------------------------

<a name="mouseup" />
### mouseup
_Defined at: [src/javascript/core/FileAPI.js:605](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L605)_


Dispatched when functional mouse button is released on top of file-picker area.

---------------------------------------


