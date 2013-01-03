# Image
_Defined at: [src/javascript/core/Image.js:29](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L29)_


Image preloading and manipulation utility. Additionally it provides access to image meta info (Exif, GPS) and raw binary data.

## Properties

* [uid](#uid)
* [ruid](#ruid)
* [name](#name)
* [size](#size)
* [width](#width)
* [height](#height)
* [type](#type)
* [meta](#meta)

## Methods

* [clone](#clone)
* [load](#load)
* [resize](#resize)
* [crop](#crop)
* [getAsBlob](#getAsBlob)
* [getAsDataURL](#getAsDataURL)
* [getAsBinaryString](#getAsBinaryString)
* [embed](#embed)
* [destroy](#destroy)

## Events

* [load](#load)
* [resize](#resize)
* [embedded](#embedded)

## Properties

<a name="uid" />
### uid
_Defined at: [src/javascript/core/Image.js:81](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L81)_


Unique id of the component

---------------------------------------

<a name="ruid" />
### ruid
_Defined at: [src/javascript/core/Image.js:89](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L89)_


Unique id of the connected runtime, if any.

---------------------------------------

<a name="name" />
### name
_Defined at: [src/javascript/core/Image.js:97](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L97)_


Name of the file, that was used to create an image, if available. If not equals to empty string.

---------------------------------------

<a name="size" />
### size
_Defined at: [src/javascript/core/Image.js:106](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L106)_


Size of the image in bytes. Actual value is set only after image is preloaded.

---------------------------------------

<a name="width" />
### width
_Defined at: [src/javascript/core/Image.js:115](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L115)_


Width of the image. Actual value is set only after image is preloaded.

---------------------------------------

<a name="height" />
### height
_Defined at: [src/javascript/core/Image.js:124](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L124)_


Height of the image. Actual value is set only after image is preloaded.

---------------------------------------

<a name="type" />
### type
_Defined at: [src/javascript/core/Image.js:133](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L133)_


Mime type of the image. Currently only image/jpeg and image/png are supported. Actual value is set only after image is preloaded.

---------------------------------------

<a name="meta" />
### meta
_Defined at: [src/javascript/core/Image.js:142](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L142)_


Holds meta info (Exif, GPS). Is populated only for image/jpeg. Actual value is set only after image is preloaded.

---------------------------------------


## Methods

<a name="clone" />
### clone(src, [exact=false])
_Defined at: [src/javascript/core/Image.js:151](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L151)_


Alias for load method, that takes another o.Image object as a source (see load).

__Arguments__

* **src** _(Image)_ Source for the image
* **[exact=false]** _(Boolean)_ Whether to activate in-depth clone mode

---------------------------------------

<a name="load" />
### load(src, [mixed])
_Defined at: [src/javascript/core/Image.js:162](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L162)_


Loads image from various sources. Currently the source for new image can be: o.Image, o.Blob/o.File or URL. 
Depending on the type of the source, arguments - differ.

When source is:
  - o.Image: Loads image from another existing o.Image object (clones it). Might be fast by default (surface clone), 
	or a bit slower, if launched in exact mode (in-depth clone). Only exact mode (enabled by passing second argument
	as - true) will copy over meta info, like Exif, GPS, IPTC data, etc.
  - o.Blob/o.File: Loads image from o.File or o.Blob object.
  - URL: Image will be downloaded from remote destination and loaded in memory.

When source is URL, Image will be downloaded from remote destination and loaded in memory.

__Arguments__

* **src** _(Image/Blob/File/String)_ Source for the image
* **[mixed]** _(Boolean/Object)_ 

__Examples__

```javascript
var img = new o.Image();
img.onload = function() {
	var blob = img.getAsBlob('image/png'); // convert to png and retrieve as blob, ready to be uploaded
	
	var formData = new o.FormData();
	formData.append('file', blob);

	var xhr = new o.XMLHttpRequest();
	xhr.onload = function() {
		// upload complete
	};
	xhr.open('post', 'upload.php');
	xhr.send(formData);
};
img.load("http://www.moxiecode.com/images/mox-logo.jpg"); // notice file extension (.jpg)
```

---------------------------------------

<a name="resize" />
### resize(width, [height=width], [crop=false])
_Defined at: [src/javascript/core/Image.js:227](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L227)_


Resizes the image to fit the specified width/height. If crop is supplied, image will be cropped to exact dimensions.

__Arguments__

* **width** _(Number)_ Resulting width
* **[height=width]** _(Number)_ Resulting height (optional, if not supplied will default to width)
* **[crop=false]** _(Boolean)_ Whether to crop the image to exact dimensions

---------------------------------------

<a name="crop" />
### crop(width, [height=width])
_Defined at: [src/javascript/core/Image.js:257](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L257)_


Alias for resize(width, height, true). (see resize)

__Arguments__

* **width** _(Number)_ Resulting width
* **[height=width]** _(Number)_ Resulting height (optional, if not supplied will default to width)

---------------------------------------

<a name="getAsBlob" />
### getAsBlob([type="image/jpeg"], [quality=90])
_Defined at: [src/javascript/core/Image.js:282](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L282)_


Retrieves image in it's current state as o.Blob object. Cannot be run on empty or image in progress (throws 
DOMException.INVALID_STATE_ERR).

__Arguments__

* **[type="image/jpeg"]** _(String)_ Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** _(Number)_ Applicable only together with mime type image/jpeg

---------------------------------------

<a name="getAsDataURL" />
### getAsDataURL([type="image/jpeg"], [quality=90])
_Defined at: [src/javascript/core/Image.js:307](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L307)_


Retrieves image in it's current state as dataURL string. Cannot be run on empty or image in progress (throws 
DOMException.INVALID_STATE_ERR).

__Arguments__

* **[type="image/jpeg"]** _(String)_ Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** _(Number)_ Applicable only together with mime type image/jpeg

---------------------------------------

<a name="getAsBinaryString" />
### getAsBinaryString([type="image/jpeg"], [quality=90])
_Defined at: [src/javascript/core/Image.js:323](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L323)_


Retrieves image in it's current state as binary string. Cannot be run on empty or image in progress (throws 
DOMException.INVALID_STATE_ERR).

__Arguments__

* **[type="image/jpeg"]** _(String)_ Mime type of resulting blob. Can either be image/jpeg or image/png
* **[quality=90]** _(Number)_ Applicable only together with mime type image/jpeg

---------------------------------------

<a name="embed" />
### embed(el, options)
_Defined at: [src/javascript/core/Image.js:339](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L339)_


Embeds the image, or better to say, it's visual representation into the specified node. Depending on the runtime 
in use, might be a canvas, or image (actual ) element or shim object (Flash or SilverLight - very rare, used for 
legacy browsers that do not have canvas or proper dataURI support).

__Arguments__

* **el** _(DOMElement)_ DOM element to insert the image object into
* **options** _(Object)_ Set of key/value pairs controlling the mime type, dimensions and cropping factor of resulting 
representation

---------------------------------------

<a name="destroy" />
### destroy
_Defined at: [src/javascript/core/Image.js:461](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L461)_


Properly destroys the image and frees resources in use. If any. Recommended way to dispose o.Image object.

---------------------------------------


## Events

<a name="load" />
### load
_Defined at: [src/javascript/core/Image.js:44](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L44)_


Dispatched when loading is complete.

---------------------------------------

<a name="resize" />
### resize
_Defined at: [src/javascript/core/Image.js:56](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L56)_


Dispatched when resize operation is complete.

---------------------------------------

<a name="embedded" />
### embedded
_Defined at: [src/javascript/core/Image.js:64](/moxiecode/moxie/blob/master/src/javascript/core/Image.js#L64)_


Dispatched when visual representation of the image is successfully embedded 
into the corresponsing container.

---------------------------------------


