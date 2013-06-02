## Table of Contents
* [Constructor](#FileDrop-method)
* [Events](#events)
	* [ready](#ready-event)
	* [dragenter](#dragenter-event)
	* [dragleave](#dragleave-event)
	* [drop](#drop-event)
	* [error](#error-event)

## Constructor
<a name="FileDrop-options-method" />
### [FileDrop(options)](/moxiecode/moxie/blob/master/src/javascript/file/FileDrop.js#L21 "Defined at: src/javascript/file/FileDrop.js:21") 

Turn arbitrary DOM element to a drop zone accepting files. Converts selected files to mOxie.File objects, to be used 
in conjunction with _mOxie.Image_, preloaded in memory with _mOxie.FileReader_ or uploaded to a server through 
_mOxie.XMLHttpRequest_.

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
		var fileDrop = new mOxie.FileDrop('drop_zone'), fileList = mOxie.get('filelist');

		fileDrop.ondrop = function() {
			mOxie.each(this.files, function(file) {
				fileList.innerHTML += '<div>' + file.name + '</div>';
			});
		};

		fileDrop.init();
	</script>
	```


<a name="events" />
## Events
<a name="ready-event" />
### ready

Dispatched when runtime is connected and drop zone is ready to accept files.

<a name="dragenter-event" />
### dragenter

Dispatched when dragging cursor enters the drop zone.

<a name="dragleave-event" />
### dragleave

Dispatched when dragging cursor leaves the drop zone.

<a name="drop-event" />
### drop

Dispatched when file is dropped onto the drop zone.

<a name="error-event" />
### error

Dispatched if error occurs.


