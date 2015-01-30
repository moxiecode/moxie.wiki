### Table of Contents
* [Constructor](#FormData-method)
* [Methods](#methods)
	* [append(name, value)](#append-namevalue-method) 
	* [hasBlob()](#hasBlob--method) 
	* [getBlob()](#getBlob--method) 
	* [getBlobName()](#getBlobName--method) 
	* [each(cb)](#each-cb-method) 

## Constructor
<a name="FormData--method" />
### [FormData()](/moxiecode/moxie/blob/master/src/javascript/xhr/FormData.js#L16 "Defined at: src/javascript/xhr/FormData.js:16") 

FormData

<a name="methods" />
## Methods

<a name="append-namevalue-method" />
### [append(name, value)](/moxiecode/moxie/blob/master/src/javascript/xhr/FormData.js#L26 "Defined at: src/javascript/xhr/FormData.js:26") 

Append another key-value pair to the FormData object

__Arguments__

* **name** `String`  
Name for the new field
* **value** `String|Blob|Array|Object`  
Value for the field

<a name="hasBlob--method" />
### [hasBlob()](/moxiecode/moxie/blob/master/src/javascript/xhr/FormData.js#L62 "Defined at: src/javascript/xhr/FormData.js:62") 

Checks if FormData contains Blob.

<a name="getBlob--method" />
### [getBlob()](/moxiecode/moxie/blob/master/src/javascript/xhr/FormData.js#L72 "Defined at: src/javascript/xhr/FormData.js:72") 

Retrieves blob.

<a name="getBlobName--method" />
### [getBlobName()](/moxiecode/moxie/blob/master/src/javascript/xhr/FormData.js#L82 "Defined at: src/javascript/xhr/FormData.js:82") 

Retrieves blob field name.

<a name="each-cb-method" />
### [each(cb)](/moxiecode/moxie/blob/master/src/javascript/xhr/FormData.js#L92 "Defined at: src/javascript/xhr/FormData.js:92") 

Loop over the fields in FormData and invoke the callback for each of them.

__Arguments__

* **cb** `Function`  
Callback to call for each field


