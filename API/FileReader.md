## Table of Contents
* [Constructor](#FileReader-method)
* [Properties](#properties)
	* [readyState](#readyState-property) 
	* [EMPTY](#EMPTY-property) `static`
	* [LOADING](#LOADING-property) `static`
	* [DONE](#DONE-property) `static`
* [Methods](#methods)
	* [readAsBinaryString(blob)](#readAsBinaryString-blob-method) 
	* [readAsDataURL(blob)](#readAsDataURL-blob-method) 
	* [readAsText(blob)](#readAsText-blob-method) 
	* [abort()](#abort--method) 
	* [destroy()](#destroy--method) 

## Constructor
<a name="FileReader--method" />
### [FileReader()](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L17 "Defined at: src/javascript/file/FileReader.js:17") 

Utility for preloading o.Blob/o.File objects in memory. By design closely follows [W3C FileReader](http://www.w3.org/TR/FileAPI/#dfn-filereader)
interface. Where possible uses native FileReader, where - not falls back to shims.

<a name="properties" />
## Properties

<a name="readyState-property" />
### [readyState](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L35 "Defined at: src/javascript/file/FileReader.js:35") 

Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING
and o.FileReader.DONE.

<a name="EMPTY-property" />
### [EMPTY](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L156 "Defined at: src/javascript/file/FileReader.js:156") `static`

Initial FileReader state

<a name="LOADING-property" />
### [LOADING](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L167 "Defined at: src/javascript/file/FileReader.js:167") `static`

FileReader switches to this state when it is preloading the source

<a name="DONE-property" />
### [DONE](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L178 "Defined at: src/javascript/file/FileReader.js:178") `static`

Preloading is complete, this is a final state


<a name="methods" />
## Methods

<a name="readAsBinaryString-blob-method" />
### [readAsBinaryString(blob)](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L49 "Defined at: src/javascript/file/FileReader.js:49") 

Initiates reading of o.File/o.Blob object contents to binary string.

__Arguments__
* **blob** `Blob|File`  
Object to preload

<a name="readAsDataURL-blob-method" />
### [readAsDataURL(blob)](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L60 "Defined at: src/javascript/file/FileReader.js:60") 

Initiates reading of o.File/o.Blob object contents to dataURL string.

__Arguments__
* **blob** `Blob|File`  
Object to preload

<a name="readAsText-blob-method" />
### [readAsText(blob)](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L74 "Defined at: src/javascript/file/FileReader.js:74") 

Initiates reading of o.File/o.Blob object contents to string.

__Arguments__
* **blob** `Blob|File`  
Object to preload

<a name="abort--method" />
### [abort()](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L84 "Defined at: src/javascript/file/FileReader.js:84") 

Aborts preloading process.

<a name="destroy--method" />
### [destroy()](/moxiecode/moxie/blob/master/src/javascript/file/FileReader.js#L108 "Defined at: src/javascript/file/FileReader.js:108") 

Destroy component and release resources.


