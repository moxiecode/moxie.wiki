# FileReader
_Defined at: [src/javascript/core/FileAPI.js:269](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L269)_ 


Utility for preloading o.Blob/o.File objects in memory. By design closely follows [W3C FileReader](http://www.w3.org/TR/FileAPI/#dfn-filereader) 
interface. Where possible uses native FileReader, where - not falls back to shims.

## Properties

* [readyState](#readyState)

## Methods

* [readAsBinaryString](#readAsBinaryString)
* [readAsDataURL](#readAsDataURL)
* [readAsText](#readAsText)
* [abort](#abort)

## Properties

<a name="readyState" />
### readyState
_Defined at: [src/javascript/core/FileAPI.js:290](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L290)_


Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING 
and o.FileReader.DONE.

---------------------------------------


## Methods

<a name="readAsBinaryString" />
### readAsBinaryString(blob)
_Defined at: [src/javascript/core/FileAPI.js:304](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L304)_


Initiates reading of o.File/o.Blob object contents to binary string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsDataURL" />
### readAsDataURL(blob)
_Defined at: [src/javascript/core/FileAPI.js:315](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L315)_


Initiates reading of o.File/o.Blob object contents to dataURL string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsText" />
### readAsText(blob)
_Defined at: [src/javascript/core/FileAPI.js:329](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L329)_


Initiates reading of o.File/o.Blob object contents to string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="abort" />
### abort
_Defined at: [src/javascript/core/FileAPI.js:339](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L339)_


Aborts preloading process.

---------------------------------------


