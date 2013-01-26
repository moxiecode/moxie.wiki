# FileDrop(options)
_Defined at: [src/javascript/file/FileDrop.js:24](/moxiecode/moxie/blob/master/src/javascript/file/FileDrop.js#L24)_


Turn arbitrary DOM element to a drop zone accepting files. Converts selected files to mOxie.File objects, to be used 
in conjunction with _mOxie.Image_, preloaded in memory with _mOxie.FileReader_ or uploaded to a server through 
_mOxie.XMLHttpRequest_.

__Arguments__

* **options** _(Object/String)_ If options has typeof string, argument is considered as options.drop_zone
	* **drop_zone** _(String/DOMElement)_ DOM Element to turn into a drop zone
	* **[accept]** _(Array)_ Array of mime types to accept. By default accepts all
	* **[required_caps]** _(Object/String)_ Set of required capabilities, that chosen runtime must support

__Examples__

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

## Events

* [ready](#ready)
* [dragenter](#dragenter)
* [dragleave](#dragleave)
* [drop](#drop)
* [error](#error)

## Events

<a name="ready" />
### ready
_Defined at: [src/javascript/file/FileDrop.js:58](/moxiecode/moxie/blob/master/src/javascript/file/FileDrop.js#L58)_


Dispatched when runtime is connected and drop zone is ready to accept files.

---------------------------------------

<a name="dragenter" />
### dragenter
_Defined at: [src/javascript/file/FileDrop.js:66](/moxiecode/moxie/blob/master/src/javascript/file/FileDrop.js#L66)_


Dispatched when dragging cursor enters the drop zone.

---------------------------------------

<a name="dragleave" />
### dragleave
_Defined at: [src/javascript/file/FileDrop.js:74](/moxiecode/moxie/blob/master/src/javascript/file/FileDrop.js#L74)_


Dispatched when dragging cursor leaves the drop zone.

---------------------------------------

<a name="drop" />
### drop
_Defined at: [src/javascript/file/FileDrop.js:82](/moxiecode/moxie/blob/master/src/javascript/file/FileDrop.js#L82)_


Dispatched when file is dropped onto the drop zone.

---------------------------------------

<a name="error" />
### error
_Defined at: [src/javascript/file/FileDrop.js:90](/moxiecode/moxie/blob/master/src/javascript/file/FileDrop.js#L90)_


Dispatched if error occurs.

---------------------------------------


