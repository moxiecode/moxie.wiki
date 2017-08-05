_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.core.utils.Mime_

### Table of Contents
* [Properties](#properties)
	* [mimes](#mimes-property)  
	* [extensions](#extensions-property)  
* [Methods](#methods)
	* [addMimeType(mimeData)](#addMimeType-method-mimeData)  
	* [getFileExtension(fileName)](#getFileExtension-method-fileName)  
	* [getFileMime(fileName)](#getFileMime-method-fileName)  

## Properties

<a name="mimes-property" />

### [mimes](/moxiecode/moxie/blob/master/src\javascript\core\utils\Mime.js#L80 "Defined at: src\javascript\core\utils\Mime.js:80") 
##### 

Map of mimes to extensions

<a name="extensions-property" />

### [extensions](/moxiecode/moxie/blob/master/src\javascript\core\utils\Mime.js#L88 "Defined at: src\javascript\core\utils\Mime.js:88") 
##### 

Map of extensions to mimes


## Methods

<a name="addMimeType-method-mimeData" />

### [addMimeType(mimeData)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Mime.js#L96 "Defined at: src\javascript\core\utils\Mime.js:96") 
##### 

Parses mimeData string into a mimes and extensions lookup maps. String should have the
following format:

application/msword,doc dot,application/pdf,pdf, ...

so mime-type followed by comma and followed by space-separated list of associated extensions,
then comma again and then another mime-type, etc.

If invoked externally will replace override internal lookup maps with user-provided data.

__Arguments__

* **mimeData** `String`  


<a name="getFileExtension-method-fileName" />

### [getFileExtension(fileName)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Mime.js#L204 "Defined at: src\javascript\core\utils\Mime.js:204") 
##### 

Extract extension from the given filename

__Arguments__

* **fileName** `String`  


<a name="getFileMime-method-fileName" />

### [getFileMime(fileName)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Mime.js#L219 "Defined at: src\javascript\core\utils\Mime.js:219") 
##### 

Get file mime-type from it's filename - will try to match the extension
against internal mime-type lookup map

__Arguments__

* **fileName** `String`  



