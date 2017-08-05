_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.file.FileReader_

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [uid](#uid-property)  
	* [readyState](#readyState-property)  
	* [result](#result-property)  
	* [error](#error-property)  
	* [EMPTY](#EMPTY-property) `static` 
	* [LOADING](#LOADING-property) `static` 
	* [DONE](#DONE-property) `static` 
* [Methods](#methods)
	* [readAsBinaryString(blob)](#readAsBinaryString-method-blob)  
	* [readAsDataURL(blob)](#readAsDataURL-method-blob)  
	* [readAsText(blob)](#readAsText-method-blob)  
	* [abort()](#abort-method)  
	* [destroy()](#destroy-method)  
* [Events](#events)
	* [loadstart](#loadstart-event) 
	* [progress](#progress-event) 
	* [load](#load-event) 
	* [abort](#abort-event) 
	* [error](#error-event) 
	* [loadend](#loadend-event) 

## Constructor
<a name="Constructor-method" />

### [moxie/file/FileReader()](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L19 "Defined at: src\javascript\file\FileReader.js:19") 

Utility for preloading o.Blob/o.File objects in memory. By design closely follows [W3C FileReader](http://www.w3.org/TR/FileAPI/#dfn-filereader)
interface. Where possible uses native FileReader, where - not falls back to shims.

## Properties

<a name="uid-property" />

### [uid](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L84 "Defined at: src\javascript\file\FileReader.js:84") 
##### 

UID of the component instance.

<a name="readyState-property" />

### [readyState](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L92 "Defined at: src\javascript\file\FileReader.js:92") 
##### 

Contains current state of FileReader object. Can take values of FileReader.EMPTY, FileReader.LOADING
and FileReader.DONE.

<a name="result-property" />

### [result](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L102 "Defined at: src\javascript\file\FileReader.js:102") 
##### 

Result of the successful read operation.

<a name="error-property" />

### [error](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L110 "Defined at: src\javascript\file\FileReader.js:110") 
##### 

Stores the error of failed asynchronous read operation.

<a name="EMPTY-property" />

### [EMPTY](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L236 "Defined at: src\javascript\file\FileReader.js:236") `static`
##### 

Initial FileReader state

<a name="LOADING-property" />

### [LOADING](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L247 "Defined at: src\javascript\file\FileReader.js:247") `static`
##### 

FileReader switches to this state when it is preloading the source

<a name="DONE-property" />

### [DONE](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L258 "Defined at: src\javascript\file\FileReader.js:258") `static`
##### 

Preloading is complete, this is a final state


## Methods

<a name="readAsBinaryString-method-blob" />

### [readAsBinaryString(blob)](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L118 "Defined at: src\javascript\file\FileReader.js:118") 
##### 

Initiates reading of File/Blob object contents to binary string.

__Arguments__

* **blob** `Blob|File`  
Object to preload

<a name="readAsDataURL-method-blob" />

### [readAsDataURL(blob)](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L128 "Defined at: src\javascript\file\FileReader.js:128") 
##### 

Initiates reading of File/Blob object contents to dataURL string.

__Arguments__

* **blob** `Blob|File`  
Object to preload

<a name="readAsText-method-blob" />

### [readAsText(blob)](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L138 "Defined at: src\javascript\file\FileReader.js:138") 
##### 

Initiates reading of File/Blob object contents to string.

__Arguments__

* **blob** `Blob|File`  
Object to preload

<a name="abort-method" />

### [abort()](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L148 "Defined at: src\javascript\file\FileReader.js:148") 
##### 

Aborts preloading process.

<a name="destroy-method" />

### [destroy()](/moxiecode/moxie/blob/master/src\javascript\file\FileReader.js#L168 "Defined at: src\javascript\file\FileReader.js:168") 
##### 

Destroy component and release resources.


## Events
<a name="loadstart-event" />

### loadstart
##### 

Dispatched when the read starts.

__Arguments__

* **event** `Object`  


<a name="progress-event" />

### progress
##### 

Dispatched while reading (and decoding) blob, and reporting partial Blob data (progess.loaded/progress.total).

__Arguments__

* **event** `Object`  


<a name="load-event" />

### load
##### 

Dispatched when the read has successfully completed.

__Arguments__

* **event** `Object`  


<a name="abort-event" />

### abort
##### 

Dispatched when the read has been aborted. For instance, by invoking the abort() method.

__Arguments__

* **event** `Object`  


<a name="error-event" />

### error
##### 

Dispatched when the read has failed.

__Arguments__

* **event** `Object`  


<a name="loadend-event" />

### loadend
##### 

Dispatched when the request has completed (either in success or failure).

__Arguments__

* **event** `Object`  



