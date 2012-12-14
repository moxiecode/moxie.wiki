# FileReader
_Defined at: [src/javascript/core/FileAPI.js:291](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L291)_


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
_Defined at: [src/javascript/core/FileAPI.js:312](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L312)_


Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING 
and o.FileReader.DONE.

---------------------------------------

<a name="EMPTY" />
### EMPTY
_Defined at: [src/javascript/core/FileAPI.js:423](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L423)_


Initial FileReader state

---------------------------------------

<a name="LOADING" />
### LOADING
_Defined at: [src/javascript/core/FileAPI.js:434](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L434)_


FileReader switches to this state when it is preloading the source

---------------------------------------

<a name="DONE" />
### DONE
_Defined at: [src/javascript/core/FileAPI.js:445](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L445)_


Preloading is complete, this is a final state

---------------------------------------


## Methods

<a name="readAsBinaryString" />
### readAsBinaryString(blob)
_Defined at: [src/javascript/core/FileAPI.js:326](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L326)_


Initiates reading of o.File/o.Blob object contents to binary string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsDataURL" />
### readAsDataURL(blob)
_Defined at: [src/javascript/core/FileAPI.js:337](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L337)_


Initiates reading of o.File/o.Blob object contents to dataURL string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsText" />
### readAsText(blob)
_Defined at: [src/javascript/core/FileAPI.js:351](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L351)_


Initiates reading of o.File/o.Blob object contents to string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="abort" />
### abort
_Defined at: [src/javascript/core/FileAPI.js:361](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L361)_


Aborts preloading process.

---------------------------------------


