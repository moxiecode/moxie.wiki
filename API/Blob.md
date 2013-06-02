## Table of Contents
* [Constructor](#Blob-method)
* [Properties](#properties)
	* [uid](#uid-property) 
	* [ruid](#ruid-property) 
	* [size](#size-property) 
	* [type](#type-property) 
* [Methods](#methods)
	* [slice([start=0])](#slice-start0-method) 
	* [getSource()](#getSource--method) 
	* [destroy()](#destroy--method) 

## Constructor
<a name="Blob-ruidblob-method" />
### [Blob(ruid, blob)](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L19 "Defined at: src/javascript/file/Blob.js:19") 



__Arguments__
* **ruid** `String`  
Unique id of the runtime, to which this blob belongs to
* **blob** `Object`  
Object "Native" blob object, as it is represented in the runtime

<a name="properties" />
## Properties

<a name="uid-property" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L56 "Defined at: src/javascript/file/Blob.js:56") 

Unique id of the component

<a name="ruid-property" />
### [ruid](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L64 "Defined at: src/javascript/file/Blob.js:64") 

Unique id of the connected runtime, if falsy, then runtime will have to be initialized 
before this Blob can be used, modified or sent

<a name="size-property" />
### [size](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L73 "Defined at: src/javascript/file/Blob.js:73") 

Size of blob

<a name="type-property" />
### [type](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L82 "Defined at: src/javascript/file/Blob.js:82") 

Mime type of blob


<a name="methods" />
## Methods

<a name="slice-start0-method" />
### [slice([start=0])](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L91 "Defined at: src/javascript/file/Blob.js:91") 



__Arguments__
* **[start=0]** `Number`  


<a name="getSource--method" />
### [getSource()](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L102 "Defined at: src/javascript/file/Blob.js:102") 

Returns "native" blob object (as it is represented in connected runtime) or null if not found

<a name="destroy--method" />
### [destroy()](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L154 "Defined at: src/javascript/file/Blob.js:154") 

Destroy Blob and free any resources it was using


