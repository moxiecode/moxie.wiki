_Plupload_ has an interesting feature - it can decrease the size of uploaded images, by dropping their resolution and quality, and optionally stripping off meta headers. It saves the bandwidth this way, quite noticeably. Since _mOxie_ historically comes from _Plupload_ and in fact represents the core for _Plupload 2_ we've extracted the whole image manipulation logic from _Plupload_ and encapsulated it into a standalone image wrapper (in the text below referred as _Image_).

## Table of Contents
* [Properties](#properties)
  * [meta](#meta-property)
* [Methods](#methods)
  * [load](#load-method)
  * [clone](#clone-method)
  * [downsize([width], [height], [crop=false], [preserveHeaders=true])](#downsize-method)
  * [embed](#embed-method)
  * [getAsDataURL, getAsBinaryString, getAsBlob](#gets-method)
* [Events](#events)
  


<a name="methods" />

## Methods

<a name="load-method" />

### load()

Our image wrapper can load image from various sources, be it dataUrl, binary string, native blob or file, moxie wrapper for blob or file, another instance of image wrapper, `img` node or even url (for full reference check [API entry](Image) for _Image_ class).

Loading process is asynchronous. On successful completion it will fire `load` event, or `error` in case of failure.

<a name="downsize-method" />

### downsize([width], [height], [crop=false], [preserveHeaders=true])

_Former resize()_.

Probably the most interesting method of the class. It can be used to drop the size of the image, either by decreasing it's quality, resolution or by stripping meta headers. It is usually a very handy thing to do, especially when used in conjunction with upload operation.

Downsize is asynchronous. On completion it fires `resize` event.

Method accepts four arguments: `width`, `height`, `crop`, `preserveHeaders`, all of which are optional - `width` and `height` default to original dimensions, `crop` deafults to _false_ and `preserveHeaders` to _true_. Purpose of these is probably obvious, but one feature is still worth mentioning - image can be dropped in size without decreasing it's resolution. This can be achieved by invoking `downsize` without arguments (or with the last arguments set to _false_ - for even more dramatic effect) and by requesting the resulting image with noticeably less quality (see [getAsDataURL, getAsBinaryString, getAsBlob](#gets)).

<a name="gets-method" />

### getAsDataURL(), getAsBinaryString(), getAsBlob()