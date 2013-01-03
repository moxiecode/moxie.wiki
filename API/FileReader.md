# FileReader
_Defined at: [src/javascript/core/FileAPI.js:287](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L287)_


Utility for preloading o.Blob/o.File objects in memory. By design closely follows [W3C FileReader](http://www.w3.org/TR/FileAPI/#dfn-filereader) 
interface. Where possible uses native FileReader, where - not falls back to shims.

## Properties

* [readyState](#readyState)
* [EMPTY](#EMPTY)
* [LOADING](#LOADING)
* [DONE](#DONE)

## Methods

* [readAsBinaryString](#readAsBinaryString)
* [readAsDataURL](#readAsDataURL)
* [readAsText](#readAsText)
* [abort](#abort)

## Properties

<a name="readyState" />
### readyState
_Defined at: [src/javascript/core/FileAPI.js:308](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L308)_


Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING 
and o.FileReader.DONE.

---------------------------------------

<a name="EMPTY" />
### EMPTY
_Defined at: [src/javascript/core/FileAPI.js:419](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L419)_


Initial FileReader state

---------------------------------------

<a name="LOADING" />
### LOADING
_Defined at: [src/javascript/core/FileAPI.js:430](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L430)_


FileReader switches to this state when it is preloading the source

---------------------------------------

<a name="DONE" />
### DONE
_Defined at: [src/javascript/core/FileAPI.js:441](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L441)_


Preloading is complete, this is a final state

---------------------------------------


## Methods

<a name="readAsBinaryString" />
### readAsBinaryString(blob)
_Defined at: [src/javascript/core/FileAPI.js:322](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L322)_


Initiates reading of o.File/o.Blob object contents to binary string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsDataURL" />
### readAsDataURL(blob)
_Defined at: [src/javascript/core/FileAPI.js:333](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L333)_


Initiates reading of o.File/o.Blob object contents to dataURL string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsText" />
### readAsText(blob)
_Defined at: [src/javascript/core/FileAPI.js:347](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L347)_


Initiates reading of o.File/o.Blob object contents to string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="abort" />
### abort
_Defined at: [src/javascript/core/FileAPI.js:357](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L357)_


Aborts preloading process.

---------------------------------------


