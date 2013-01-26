# FileReader
_Defined at: [src/javascript/file/FileReader.js:20](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L20)_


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
_Defined at: [src/javascript/file/FileReader.js:39](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L39)_


Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING
and o.FileReader.DONE.

---------------------------------------

<a name="EMPTY" />
### EMPTY
_Defined at: [src/javascript/file/FileReader.js:148](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L148)_


Initial FileReader state

---------------------------------------

<a name="LOADING" />
### LOADING
_Defined at: [src/javascript/file/FileReader.js:159](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L159)_


FileReader switches to this state when it is preloading the source

---------------------------------------

<a name="DONE" />
### DONE
_Defined at: [src/javascript/file/FileReader.js:170](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L170)_


Preloading is complete, this is a final state

---------------------------------------


## Methods

<a name="readAsBinaryString" />
### readAsBinaryString(blob)
_Defined at: [src/javascript/file/FileReader.js:53](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L53)_


Initiates reading of o.File/o.Blob object contents to binary string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsDataURL" />
### readAsDataURL(blob)
_Defined at: [src/javascript/file/FileReader.js:64](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L64)_


Initiates reading of o.File/o.Blob object contents to dataURL string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="readAsText" />
### readAsText(blob)
_Defined at: [src/javascript/file/FileReader.js:78](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L78)_


Initiates reading of o.File/o.Blob object contents to string.

__Arguments__

* **blob** _(Blob/File)_ Object to preload

---------------------------------------

<a name="abort" />
### abort
_Defined at: [src/javascript/file/FileReader.js:88](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L88)_


Aborts preloading process.

---------------------------------------


