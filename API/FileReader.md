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
### [readyState](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L290)

Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING 
and o.FileReader.DONE.

---------------------------------------


## Methods

<a name="readAsBinaryString" />
### [readAsBinaryString](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L304)

Initiates reading of o.File/o.Blob object contents to binary string.

__Arguments__

* **blob** _**(Blob/File)**_ Object to preload

---------------------------------------

<a name="readAsDataURL" />
### [readAsDataURL](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L315)

Initiates reading of o.File/o.Blob object contents to dataURL string.

__Arguments__

* **blob** _**(Blob/File)**_ Object to preload

---------------------------------------

<a name="readAsText" />
### [readAsText](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L329)

Initiates reading of o.File/o.Blob object contents to string.

__Arguments__

* **blob** _**(Blob/File)**_ Object to preload

---------------------------------------

<a name="abort" />
### [abort](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L339)

Aborts preloading process.

---------------------------------------


