# FileReader
[_Defined in: src/javascript/core/FileAPI.js:269_](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L269) 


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

Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING 
and o.FileReader.DONE.

---------------------------------------


## Methods

<a name="readAsBinaryString" />
### readAsBinaryString

Initiates reading of o.File/o.Blob object contents to binary string.

__Arguments__

* blob _**(Blob/File)**_ Object to preload

---------------------------------------

<a name="readAsDataURL" />
### readAsDataURL

Initiates reading of o.File/o.Blob object contents to dataURL string.

__Arguments__

* blob _**(Blob/File)**_ Object to preload

---------------------------------------

<a name="readAsText" />
### readAsText

Initiates reading of o.File/o.Blob object contents to string.

__Arguments__

* blob _**(Blob/File)**_ Object to preload

---------------------------------------

<a name="abort" />
### abort

Aborts preloading process.

---------------------------------------


