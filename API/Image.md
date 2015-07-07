_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [uid](#uid-property) 
	* [ruid](#ruid-property) 
	* [name](#name-property) 
	* [size](#size-property) 
	* [width](#width-property) 
	* [height](#height-property) 
	* [type](#type-property) 
	* [meta](#meta-property) 
* [Methods](#methods)
	* [clone(src, [exact=false])](#clone-method-srcexactfalse) 
	* [load(src, [mixed])](#load-method-srcmixed) 
	* [downsize(opts)](#downsize-method-opts) 
	* [crop(width, [height=width], [preserveHeaders=true])](#crop-method-widthheightwidthpreserveHeaderstrue) 
	* [getAsBlob([type="image/jpeg"], [quality=90])](#getAsBlob-method-typeimagejpegquality90) 
	* [getAsDataURL([type="image/jpeg"], [quality=90])](#getAsDataURL-method-typeimagejpegquality90) 
	* [getAsBinaryString([type="image/jpeg"], [quality=90])](#getAsBinaryString-method-typeimagejpegquality90) 
	* [embed(el, [opts], [type="image/jpeg"], [quality=90], [crop=false])](#embed-method-eloptstypeimagejpegquality90cropfalse) 
	* [destroy()](#destroy-method) 
* [Events](#events)
	* [load](#load-event)
	* [resize](#resize-event)
	* [embedded](#embedded-event)

## Constructor
<a name="Constructor-method" />
### [Constructor()](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L26 "Defined at: src/javascript/image/Image.js:26") 

Image preloading and manipulation utility. Additionally it provides access to image meta info (Exif, GPS) and raw binary data.

<a name="properties" />
## Properties

<a name="uid-property" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L69 "Defined at: src/javascript/image/Image.js:69") 

Unique id of the component

<a name="ruid-property" />
### [ruid](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L77 "Defined at: src/javascript/image/Image.js:77") 

Unique id of the connected runtime, if any.

<a name="name-property" />
### [name](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L85 "Defined at: src/javascript/image/Image.js:85") 

Name of the file, that was used to create an image, if available. If not equals to empty string.

<a name="size-property" />
### [size](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L94 "Defined at: src/javascript/image/Image.js:94") 

Size of the image in bytes. Actual value is set only after image is preloaded.

<a name="width-property" />
### [width](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L103 "Defined at: src/javascript/image/Image.js:103") 

Width of the image. Actual value is set only after image is preloaded.

<a name="height-property" />
### [height](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L112 "Defined at: src/javascript/image/Image.js:112") 

Height of the image. Actual value is set only after image is preloaded.

<a name="type-property" />
### [type](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L121 "Defined at: src/javascript/image/Image.js:121") 

Mime type of the image. Currently only image/jpeg and image/png are supported. Actual value is set only after image is preloaded.

<a name="meta-property" />
### [meta](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L130 "Defined at: src/javascript/image/Image.js:130") 

Holds meta info (Exif, GPS). Is populated only for image/jpeg. Actual value is set only after image is preloaded.


<a name="methods" />
## Methods

<a name="clone-method-srcexactfalse" />
### [clone(src, [exact=false])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L139 "Defined at: src/javascript/image/Image.js:139") 

Alias for load method, that takes another mOxie.Image object as a source (see load).

__Arguments__

* **src** `Image`  
Source for the image
* **[exact=false]** `Boolean`  
Whether to activate in-depth clone mode

<a name="load-method-srcmixed" />
### [load(src, [mixed])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L150 "Defined at: src/javascript/image/Image.js:150") 

Loads image from various sources. Currently the source for new image can be: mOxie.Image, mOxie.Blob/mOxie.File, 
native Blob/File, dataUrl or URL. Depending on the type of the source, arguments - differ. When source is URL, 
Image will be downloaded from remote destination and loaded in memory.

__Arguments__

* **src** `Image|Blob|File|String`  
Source for the image
* **[mixed]** `Boolean|Object`  


__Example__
```javascript

	var img = new mOxie.Image();
	img.onload = function() {
		var blob = img.getAsBlob();
		
		var formData = new mOxie.FormData();
		formData.append('file', blob);

		var xhr = new mOxie.XMLHttpRequest();
		xhr.onload = function() {
			// upload complete
		};
		xhr.open('post', 'upload.php');
		xhr.send(formData);
	};
	img.load("http://www.moxiecode.com/images/mox-logo.jpg"); // notice file extension (.jpg)
```


<a name="downsize-method-opts" />
### [downsize(opts)](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L181 "Defined at: src/javascript/image/Image.js:181") 

Downsizes the image to fit the specified width/height. If crop is supplied, image will be cropped to exact dimensions.

__Arguments__

* **opts** `Object`  

	* **width** `Number`  
	Resulting width
	* **[height=width]** `Number`  
	Resulting height (optional, if not supplied will default to width)
	* **[crop=false]** `Boolean`  
	Whether to crop the image to exact dimensions
	* **[preserveHeaders=true]** `Boolean`  
	Whether to preserve meta headers (on JPEGs after resize)
	* **[resample=false]** `String`  
	Resampling algorithm to use for resizing

<a name="crop-method-widthheightwidthpreserveHeaderstrue" />
### [crop(width, [height=width], [preserveHeaders=true])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L232 "Defined at: src/javascript/image/Image.js:232") 

Alias for downsize(width, height, true). (see downsize)

__Arguments__

* **width** `Number`  
Resulting width
* **[height=width]** `Number`  
Resulting height (optional, if not supplied will default to width)
* **[preserveHeaders=true]** `Boolean`  
Whether to preserve meta headers (on JPEGs after resize)

<a name="getAsBlob-method-typeimagejpegquality90" />
### [getAsBlob([type="image/jpeg"], [quality=90])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L253 "Defined at: src/javascript/image/Image.js:253") 

Retrieves image in it's current state as mOxie.Blob object. Cannot be run on empty or image in progress (throws
DOMException.INVALID_STATE_ERR).

__Arguments__

* **[type="image/jpeg"]** `String`  
Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** `Number`  
Applicable only together with mime type image/jpeg

<a name="getAsDataURL-method-typeimagejpegquality90" />
### [getAsDataURL([type="image/jpeg"], [quality=90])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L269 "Defined at: src/javascript/image/Image.js:269") 

Retrieves image in it's current state as dataURL string. Cannot be run on empty or image in progress (throws
DOMException.INVALID_STATE_ERR).

__Arguments__

* **[type="image/jpeg"]** `String`  
Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** `Number`  
Applicable only together with mime type image/jpeg

<a name="getAsBinaryString-method-typeimagejpegquality90" />
### [getAsBinaryString([type="image/jpeg"], [quality=90])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L285 "Defined at: src/javascript/image/Image.js:285") 

Retrieves image in it's current state as binary string. Cannot be run on empty or image in progress (throws
DOMException.INVALID_STATE_ERR).

__Arguments__

* **[type="image/jpeg"]** `String`  
Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** `Number`  
Applicable only together with mime type image/jpeg

<a name="embed-method-eloptstypeimagejpegquality90cropfalse" />
### [embed(el, [opts], [type="image/jpeg"], [quality=90], [crop=false])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L299 "Defined at: src/javascript/image/Image.js:299") 

Embeds a visual representation of the image into the specified node. Depending on the runtime, 
it might be a canvas, an img node or a thrid party shim object (Flash or SilverLight - very rare, 
can be used in legacy browsers that do not have canvas or proper dataURI support).

__Arguments__

* **el** `DOMElement`  
DOM element to insert the image object into
* **[opts]** `Object`  

	* **[width]** `Number`  
	The width of an embed (defaults to the image width)
	* **[height]** `Number`  
	The height of an embed (defaults to the image height)
* **[type="image/jpeg"]** `String`  
Mime type
* **[quality=90]** `Number`  
Quality of an embed, if mime type is image/jpeg
* **[crop=false]** `Boolean`  
Whether to crop an embed to the specified dimensions

<a name="destroy-method" />
### [destroy()](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L430 "Defined at: src/javascript/image/Image.js:430") 

Properly destroys the image and frees resources in use. If any. Recommended way to dispose mOxie.Image object.


<a name="events" />
## Events
<a name="load-event" />
### load

Dispatched when loading is complete.

__Arguments__

* **event** `Object`  


<a name="resize-event" />
### resize

Dispatched when resize operation is complete.

__Arguments__

* **event** `Object`  


<a name="embedded-event" />
### embedded

Dispatched when visual representation of the image is successfully embedded
into the corresponsing container.

__Arguments__

* **event** `Object`  



