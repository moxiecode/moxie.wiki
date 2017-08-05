_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.file.FileInput_

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [files](#files-property)  
* [Methods](#methods)
	* [init()](#init-method)  
	* [getOption()](#getOption-method)  
	* [setOption()](#setOption-method)  
	* [disable([state=true])](#disable-method-statetrue)  
	* [refresh()](#refresh-method)  
	* [destroy()](#destroy-method)  
* [Events](#events)
	* [ready](#ready-event) 
	* [refresh](#refresh-event) 
	* [change](#change-event) 
	* [mouseenter](#mouseenter-event) 
	* [mouseleave](#mouseleave-event) 
	* [mousedown](#mousedown-event) 
	* [mouseup](#mouseup-event) 

## Constructor
<a name="Constructor-method" />

### [moxie/file/FileInput(options)](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L22 "Defined at: src\javascript\file\FileInput.js:22") 

Provides a convenient way to create cross-browser file-picker. Generates file selection dialog on click,
converts selected files to _File_ objects, to be used in conjunction with _Image_, preloaded in memory
with _FileReader_ or uploaded to a server through _XMLHttpRequest_.

__Arguments__

* **options** `Object|String|DOMElement`  
If options is string or node, argument is considered as _browse\_button_.
	* **browse_button** `String|DOMElement`  
	DOM Element to turn into file picker.
	* **[accept]** `Array`  
	Array of mime types to accept. By default accepts all.
	* **[multiple=false]** `Boolean`  
	Enable selection of multiple files.
	* **[directory=false]** `Boolean`  
	Turn file input into the folder input (cannot be both at the same time).
	* **[container]** `String|DOMElement`  
	DOM Element to use as a container for file-picker. Defaults to parentNode 
	for _browse\_button_.
	* **[required_caps]** `Object|String`  
	Set of required capabilities, that chosen runtime must support.

__Example__
```html

	<div id="container">
		<a id="file-picker" href="javascript:;">Browse...</a>
	</div>

	<script>
		var fileInput = new mOxie.FileInput({
			browse_button: 'file-picker', // or document.getElementById('file-picker')
			container: 'container',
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

<a name="files-property" />

### [files](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L212 "Defined at: src\javascript\file\FileInput.js:212") 
##### 

Array of selected mOxie.File objects


## Methods

<a name="init-method" />

### [init()](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L221 "Defined at: src\javascript\file\FileInput.js:221") 
##### 

Initializes the file-picker, connects it to runtime and dispatches event ready when done.

<a name="getOption-method" />

### [getOption()](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L274 "Defined at: src\javascript\file\FileInput.js:274") 
##### 

Get current option value by its name

__Arguments__


<a name="setOption-method" />

### [setOption()](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L286 "Defined at: src\javascript\file\FileInput.js:286") 
##### 

Sets a new value for the option specified by name

__Arguments__


<a name="disable-method-statetrue" />

### [disable([state=true])](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L318 "Defined at: src\javascript\file\FileInput.js:318") 
##### 

Disables file-picker element, so that it doesn't react to mouse clicks.

__Arguments__

* **[state=true]** `Boolean`  
Disable component if - true, enable if - false

<a name="refresh-method" />

### [refresh()](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L332 "Defined at: src\javascript\file\FileInput.js:332") 
##### 

Reposition and resize dialog trigger to match the position and size of browse_button element.

<a name="destroy-method" />

### [destroy()](/moxiecode/moxie/blob/master/src\javascript\file\FileInput.js#L342 "Defined at: src\javascript\file\FileInput.js:342") 
##### 

Destroy component.


## Events
<a name="ready-event" />

### ready
##### 

Dispatched when runtime is connected and file-picker is ready to be used.

__Arguments__

* **event** `Object`  


<a name="refresh-event" />

### refresh
##### 

Dispatched right after [ready](#event_ready) event, and whenever [refresh()](#method_refresh) is invoked. 
Check [corresponding documentation entry](#method_refresh) for more info.

__Arguments__

* **event** `Object`  


<a name="change-event" />

### change
##### 

Dispatched when selection of files in the dialog is complete.

__Arguments__

* **event** `Object`  


<a name="mouseenter-event" />

### mouseenter
##### 

Dispatched when mouse cursor enters file-picker area. Can be used to style element
accordingly.

__Arguments__

* **event** `Object`  


<a name="mouseleave-event" />

### mouseleave
##### 

Dispatched when mouse cursor leaves file-picker area. Can be used to style element
accordingly.

__Arguments__

* **event** `Object`  


<a name="mousedown-event" />

### mousedown
##### 

Dispatched when functional mouse button is pressed on top of file-picker area.

__Arguments__

* **event** `Object`  


<a name="mouseup-event" />

### mouseup
##### 

Dispatched when functional mouse button is released on top of file-picker area.

__Arguments__

* **event** `Object`  



