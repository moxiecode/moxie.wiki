## Table of Contents
* [Constructor](#Image-method)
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
	* [clone(src, [exact=false])](#clone-src-exact-false-method)
	* [load(src, [mixed])](#load-src-mixed-method)
	* [downsize(width, [height=width], [crop=false], [preserveHeaders=true])](#downsize-width-height-width-crop-false-preserveHeaders-true-method)
	* [crop(width, [height=width], [preserveHeaders=true])](#crop-width-height-width-preserveHeaders-true-method)
	* [getAsBlob([type="image/jpeg"], [quality=90])](#getAsBlob--type-image-jpeg-quality-90-method)
	* [getAsDataURL([type="image/jpeg"], [quality=90])](#getAsDataURL--type-image-jpeg-quality-90-method)
	* [getAsBinaryString([type="image/jpeg"], [quality=90])](#getAsBinaryString--type-image-jpeg-quality-90-method)
	* [embed(el, options)](#embed-el-optionsmethod)
	* [destroy()](#destroy-method)
* [Events](#events)
	* [load](#load-event)
	* [resize](#resize-event)
	* [embedded](#embedded-event)

## Constructor
<a name="Image-method" />
### [Image()](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L26 "Defined at: src/javascript/image/Image.js:26")

Image preloading and manipulation utility. Additionally it provides access to image meta info (Exif, GPS) and raw binary data.

<a name="properties" />
## Properties

<a name="uid-property" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L68 "Defined at: src/javascript/image/Image.js:68")

Unique id of the component

<a name="ruid-property" />
### [ruid](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L76 "Defined at: src/javascript/image/Image.js:76")

Unique id of the connected runtime, if any.

<a name="name-property" />
### [name](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L84 "Defined at: src/javascript/image/Image.js:84")

Name of the file, that was used to create an image, if available. If not equals to empty string.

<a name="size-property" />
### [size](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L93 "Defined at: src/javascript/image/Image.js:93")

Size of the image in bytes. Actual value is set only after image is preloaded.

<a name="width-property" />
### [width](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L102 "Defined at: src/javascript/image/Image.js:102")

Width of the image. Actual value is set only after image is preloaded.

<a name="height-property" />
### [height](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L111 "Defined at: src/javascript/image/Image.js:111")

Height of the image. Actual value is set only after image is preloaded.

<a name="type-property" />
### [type](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L120 "Defined at: src/javascript/image/Image.js:120")

Mime type of the image. Currently only image/jpeg and image/png are supported. Actual value is set only after image is preloaded.

<a name="meta-property" />
### [meta](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L129 "Defined at: src/javascript/image/Image.js:129")

Holds meta info (Exif, GPS). Is populated only for image/jpeg. Actual value is set only after image is preloaded.


<a name="methods" />
## Methods

<a name="clone-src-exact-false-method" />
### [clone(src, [exact=false])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L138 "Defined at: src/javascript/image/Image.js:138")

Alias for load method, that takes another mOxie.Image object as a source (see load).

__Arguments__
* **src** `Image`  
Source for the image
* **[exact=false]** `Boolean`  
Whether to activate in-depth clone mode

<a name="load-src-mixed-method" />
### [load(src, [mixed])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L149 "Defined at: src/javascript/image/Image.js:149")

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


<a name="downsize-width-height-width-crop-false-preserveHeaders-true-method" />
### [downsize(width, [height=width], [crop=false], [preserveHeaders=true])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L187 "Defined at: src/javascript/image/Image.js:187")

Downsizes the image to fit the specified width/height. If crop is supplied, image will be cropped to exact dimensions.

__Arguments__
* **width** `Number`  
Resulting width
* **[height=width]** `Number`  
Resulting height (optional, if not supplied will default to width)
* **[crop=false]** `Boolean`  
Whether to crop the image to exact dimensions
* **[preserveHeaders=true]** `Boolean`  
Whether to preserve meta headers (on JPEGs after resize)

<a name="crop-width-height-width-preserveHeaders-true-method" />
### [crop(width, [height=width], [preserveHeaders=true])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L214 "Defined at: src/javascript/image/Image.js:214")

Alias for downsize(width, height, true). (see downsize)

__Arguments__
* **width** `Number`  
Resulting width
* **[height=width]** `Number`  
Resulting height (optional, if not supplied will default to width)
* **[preserveHeaders=true]** `Boolean`  
Whether to preserve meta headers (on JPEGs after resize)

<a name="getAsBlob--type-image-jpeg-quality-90-method" />
### [getAsBlob([type="image/jpeg"], [quality=90])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L235 "Defined at: src/javascript/image/Image.js:235")

Retrieves image in it's current state as mOxie.Blob object. Cannot be run on empty or image in progress (throws
DOMException.INVALID_STATE_ERR).

__Arguments__
* **[type="image/jpeg"]** `String`  
Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** `Number`  
Applicable only together with mime type image/jpeg

<a name="getAsDataURL--type-image-jpeg-quality-90-method" />
### [getAsDataURL([type="image/jpeg"], [quality=90])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L260 "Defined at: src/javascript/image/Image.js:260")

Retrieves image in it's current state as dataURL string. Cannot be run on empty or image in progress (throws
DOMException.INVALID_STATE_ERR).

__Arguments__
* **[type="image/jpeg"]** `String`  
Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** `Number`  
Applicable only together with mime type image/jpeg

<a name="getAsBinaryString--type-image-jpeg-quality-90-method" />
### [getAsBinaryString([type="image/jpeg"], [quality=90])](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L276 "Defined at: src/javascript/image/Image.js:276")

Retrieves image in it's current state as binary string. Cannot be run on empty or image in progress (throws
DOMException.INVALID_STATE_ERR).

__Arguments__
* **[type="image/jpeg"]** `String`  
Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** `Number`  
Applicable only together with mime type image/jpeg

<a name="embed-el-optionsmethod" />
### [embed(el, options)](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L290 "Defined at: src/javascript/image/Image.js:290")

Embeds the image, or better to say, it's visual representation into the specified node. Depending on the runtime
in use, might be a canvas, or image (actual ) element or shim object (Flash or SilverLight - very rare, used for
legacy browsers that do not have canvas or proper dataURI support).

__Arguments__
* **el** `DOMElement`  
DOM element to insert the image object into
* **options** `Object`  
Set of key/value pairs controlling the mime type, dimensions and cropping factor of resulting
representation

<a name="destroy-method" />
### [destroy()](/moxiecode/moxie/blob/master/src/javascript/image/Image.js#L415 "Defined at: src/javascript/image/Image.js:415")

Properly destroys the image and frees resources in use. If any. Recommended way to dispose mOxie.Image object.


<a name="events" />
## Events
<a name="load-event" />
### load

Dispatched when loading is complete.

<a name="resize-event" />
### resize

Dispatched when resize operation is complete.

<a name="embedded-event" />
### embedded

Dispatched when visual representation of the image is successfully embedded
into the corresponsing container.


