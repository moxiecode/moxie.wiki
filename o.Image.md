o.Image is image preloading and manipulation utility. Additionally it provides access to image meta info (Exif, GPS) and raw binary data. 

## Constructor

```javascript
var img = new o.Image();
````

## Properties

* [name](#name)
* [size](#size)
* [width](#width)
* [height](#height)
* [type](#type)
* [meta](#meta)

## Methods

* [load](#load)
* [clone](#clone)
* [resize](#resize)
* [crop](#crop)
* [getAsBlob](#getAsBlob)
* [getAsDataURL](#getAsDataURL)
* [getAsBinaryString](#getAsBinaryString)
* [embed](#embed)
* [destroy](#destroy)

## Properties

<a name="name" />
### name

Name of the file, that was used to create an image, if available. If not equals to empty string.

---------------------------------------

<a name="size" />
### size

Size of the image in bytes. Actual value is set only after image is preloaded. By default is 0.

---------------------------------------

<a name="width" />
### width

Width of the image. Actual value is set only after image is preloaded. By default is 0.

---------------------------------------

<a name="height" />
### height

Height of the image. Actual value is set only after image is preloaded. By default is 0.

---------------------------------------

<a name="type" />
### type

Mime type of the image. Currently only _image/jpeg_ and _image/png_ are supported. Actual value is set only after image is preloaded. By default is empty string.

---------------------------------------

<a name="meta" />
### meta

Holds meta info (Exif, GPS). Is populated only for _image/jpeg_. Actual value is set only after image is preloaded. By default is empty object.

## Methods

<a name="load" />
### load()

Loads image from various sources. Currently the source for new image can be: o.Image (another existing image), o.Blob/o.File or URL (image will be downloaded from remote destination and loaded in memory). Depending on the type of the source, arguments - differ.

#### load(src, exact)

Loads image from another existing o.Image object (clones it). Might be fast by default (surface clone), or a bit slower, if launched in exact mode (in-depth clone). Only exact mode will copy over meta info, like Exif, GPS, IPTC data, etc.

__Arguments__

* src - o.Image object to load from
* exact - true/false. If true, resulting image will be an "exact" copy of the source and mere visual copycat - otherwise. Default is false.

#### load(src)

Loads image from o.File or o.Blob object.

__Arguments__

* src - o.File/o.Blob object to load from

---------------------------------------

<a name="clone" />
### clone(src, exact)

Alias for load method, that takes another o.Image object as a source (see [load](#load)).

---------------------------------------

<a name="resize" />
### resize(width, height, crop)

Resizes the image to fit the specified width/height. If crop is supplied, image will be cropped to exact dimensions.

__Arguments__

* width - Resulting width (required)
* height - Resulting height (optional, if not supplied will default to width)
* crop - true/false. Whether to crop the image to exact dimensions. Default is false.

---------------------------------------

<a name="crop" />
### crop(width, height)

Alias for resize(width, height, true). (see [resize](#crop))

---------------------------------------

<a name="getAsBlob" />
### getAsBlob(type, quality)

Retrieves image in it's current state as o.Blob object. Cannot be run on empty or image in progress (throws DOMException.INVALID_STATE_ERR).

__Arguments__

* type - Mime type of resulting blob. Can either be _image/jpeg_ or _image/png_. Default is _image/jpeg_.
* quality - Applicable only together with mime type _image/jpeg_. Default - 90.

---------------------------------------

<a name="getAsDataURL" />
### getAsDataURL(type, quality)

Retrieves image in it's current state as dataURL string. Cannot be run on empty or image in progress (throws DOMException.INVALID_STATE_ERR).

__Arguments__

* type - Mime type of resulting blob. Can either be _image/jpeg_ or _image/png_. Default is _image/jpeg_.
* quality - Applicable only together with mime type _image/jpeg_. Default - 90.

---------------------------------------

<a name="getAsBinaryString" />
### getAsBinaryString(type, quality)

Retrieves image in it's current state as binary string. Cannot be run on empty or image in progress (throws DOMException.INVALID_STATE_ERR).

__Arguments__

* type - Mime type of resulting blob. Can either be _image/jpeg_ or _image/png_. Default is _image/jpeg_.
* quality - Applicable only together with mime type _image/jpeg_. Default - 90.

---------------------------------------

<a name="embed" />
### embed(el, options)

Embeds the image, or better to say, it's visual representation into the specified node. Depending on the runtime in use, might be a canvas, or image (actual <img />) element or shim object (Flash or SilverLight - very rare, used for legacy browsers that do not have canvas or proper dataURI support).

* el - DOM element to insert the image object into.
* options - Set of key/value pairs controlling the mime type, dimensions and cropping factor of resulting representation.

---------------------------------------

<a name="destroy" />
### destroy()

Properly destroys the image and frees resources in use. If any. Recommended way to dispose o.Image object.

## Events
* [onload](#onload)