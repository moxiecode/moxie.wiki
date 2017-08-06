_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.file.FileDrop_

### Table of Contents
* [Constructor](#Constructor-method)
* [Events](#events)
	* [ready](#ready-event) 
	* [dragenter](#dragenter-event) 
	* [dragleave](#dragleave-event) 
	* [drop](#drop-event) 
	* [error](#error-event) 

## Constructor
<a name="Constructor-method" />

### [FileDrop(options)](/moxiecode/moxie/blob/master/src\javascript\file\FileDrop.js#L22 "Defined at: src\javascript\file\FileDrop.js:22") 

Turn arbitrary DOM element to a drop zone accepting files. Converts selected files to _File_ objects, to be used 
in conjunction with _Image_, preloaded in memory with _FileReader_ or uploaded to a server through 
_XMLHttpRequest_.

__Arguments__

* **options** `Object|String`  
If options has typeof string, argument is considered as options.drop_zone
	* **drop_zone** `String|DOMElement`  
	DOM Element to turn into a drop zone
	* **[accept]** `Array`  
	Array of mime types to accept. By default accepts all
	* **[required_caps]** `Object|String`  
	Set of required capabilities, that chosen runtime must support

__Example__
```html

	<div id="drop_zone">
		Drop files here
	</div>
	<br />
	<div id="filelist"></div>

	<script type="text/javascript">
		var fileDrop = new moxie.file.FileDrop('drop_zone'), fileList = moxie.utils.Dom.get('filelist');

		fileDrop.ondrop = function() {
			moxie.utils.Basic.each(this.files, function(file) {
				fileList.innerHTML += '<div>' + file.name + '</div>';
			});
		};

		fileDrop.init();
	</script>
```


## Events
<a name="ready-event" />

### ready
##### 

Dispatched when runtime is connected and drop zone is ready to accept files.

__Arguments__

* **event** `Object`  


<a name="dragenter-event" />

### dragenter
##### 

Dispatched when dragging cursor enters the drop zone.

__Arguments__

* **event** `Object`  


<a name="dragleave-event" />

### dragleave
##### 

Dispatched when dragging cursor leaves the drop zone.

__Arguments__

* **event** `Object`  


<a name="drop-event" />

### drop
##### 

Dispatched when file is dropped onto the drop zone.

__Arguments__

* **event** `Object`  


<a name="error-event" />

### error
##### 

Dispatched if error occurs.

__Arguments__

* **event** `Object`  



