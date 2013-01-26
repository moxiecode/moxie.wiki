# FileInput(options)
_Defined at: [src/javascript/file/FileInput.js:24](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L24)_


Provides a convenient way to create cross-browser file-picker. Generates file selection dialog on click,
converts selected files to mOxie.File objects, to be used in conjunction with _mOxie.Image_, preloaded in memory
with _mOxie.FileReader_ or uploaded to a server through _mOxie.XMLHttpRequest_.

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
		var fileInput = new mOxie.FileInput({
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
_Defined at: [src/javascript/file/FileInput.js:189](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L189)_


Array of selected mOxie.File objects

---------------------------------------


## Methods

<a name="init" />
### init
_Defined at: [src/javascript/file/FileInput.js:198](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L198)_


Initializes the file-picker, connects it to runtime and dispatches event ready when done.

---------------------------------------

<a name="disable" />
### disable([state=true])
_Defined at: [src/javascript/file/FileInput.js:249](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L249)_


Disables file-picker element, so that it doesn't react to mouse clicks.

__Arguments__

* **[state=true]** _(Boolean)_ Disable component if - true, enable if - false

---------------------------------------


## Events

<a name="ready" />
### ready
_Defined at: [src/javascript/file/FileInput.js:65](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L65)_


Dispatched when runtime is connected and file-picker is ready to be used.

---------------------------------------

<a name="change" />
### change
_Defined at: [src/javascript/file/FileInput.js:73](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L73)_


Dispatched when selection of files in the dialog is complete.

---------------------------------------

<a name="mouseenter" />
### mouseenter
_Defined at: [src/javascript/file/FileInput.js:83](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L83)_


Dispatched when mouse cursor enters file-picker area. Can be used to style element
accordingly.

---------------------------------------

<a name="mouseleave" />
### mouseleave
_Defined at: [src/javascript/file/FileInput.js:92](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L92)_


Dispatched when mouse cursor leaves file-picker area. Can be used to style element
accordingly.

---------------------------------------

<a name="mousedown" />
### mousedown
_Defined at: [src/javascript/file/FileInput.js:101](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L101)_


Dispatched when functional mouse button is pressed on top of file-picker area.

---------------------------------------

<a name="mouseup" />
### mouseup
_Defined at: [src/javascript/file/FileInput.js:109](/moxiecode/moxie/blob/master/src/javascript/file/FileInput.js#L109)_


Dispatched when functional mouse button is released on top of file-picker area.

---------------------------------------


