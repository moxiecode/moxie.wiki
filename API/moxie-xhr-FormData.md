_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.xhr.FormData_

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
	* [append(name, value)](#append-method-namevalue)  
	* [hasBlob()](#hasBlob-method)  
	* [getBlob()](#getBlob-method)  
	* [getBlobName()](#getBlobName-method)  
	* [each(cb)](#each-method-cb)  

## Constructor
<a name="Constructor-method" />

### [moxie/xhr/FormData()](/moxiecode/moxie/blob/master/src\javascript\xhr\FormData.js#L16 "Defined at: src\javascript\xhr\FormData.js:16") 

FormData

## Methods

<a name="append-method-namevalue" />

### [append(name, value)](/moxiecode/moxie/blob/master/src\javascript\xhr\FormData.js#L26 "Defined at: src\javascript\xhr\FormData.js:26") 
##### 

Append another key-value pair to the FormData object

__Arguments__

* **name** `String`  
Name for the new field
* **value** `String|Blob|Array|Object`  
Value for the field

<a name="hasBlob-method" />

### [hasBlob()](/moxiecode/moxie/blob/master/src\javascript\xhr\FormData.js#L62 "Defined at: src\javascript\xhr\FormData.js:62") 
##### 

Checks if FormData contains Blob.

<a name="getBlob-method" />

### [getBlob()](/moxiecode/moxie/blob/master/src\javascript\xhr\FormData.js#L72 "Defined at: src\javascript\xhr\FormData.js:72") 
##### 

Retrieves blob.

<a name="getBlobName-method" />

### [getBlobName()](/moxiecode/moxie/blob/master/src\javascript\xhr\FormData.js#L82 "Defined at: src\javascript\xhr\FormData.js:82") 
##### 

Retrieves blob field name.

<a name="each-method-cb" />

### [each(cb)](/moxiecode/moxie/blob/master/src\javascript\xhr\FormData.js#L92 "Defined at: src\javascript\xhr\FormData.js:92") 
##### 

Loop over the fields in FormData and invoke the callback for each of them.

__Arguments__

* **cb** `Function`  
Callback to call for each field


