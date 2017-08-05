_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.file.Blob_

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [uid](#uid-property)  
	* [ruid](#ruid-property)  
	* [size](#size-property)  
	* [type](#type-property)  
* [Methods](#methods)
	* [slice([start=0])](#slice-method-start0)  
	* [getSource()](#getSource-method)  
	* [destroy()](#destroy-method)  

## Constructor
<a name="Constructor-method" />

### [moxie/file/Blob(ruid, blob)](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L19 "Defined at: src\javascript\file\Blob.js:19") 



__Arguments__

* **ruid** `String`  
Unique id of the runtime, to which this blob belongs to
* **blob** `Object`  
Object "Native" blob object, as it is represented in the runtime

## Properties

<a name="uid-property" />

### [uid](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L57 "Defined at: src\javascript\file\Blob.js:57") 
##### 

Unique id of the component

<a name="ruid-property" />

### [ruid](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L65 "Defined at: src\javascript\file\Blob.js:65") 
##### 

Unique id of the connected runtime, if falsy, then runtime will have to be initialized 
before this Blob can be used, modified or sent

<a name="size-property" />

### [size](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L74 "Defined at: src\javascript\file\Blob.js:74") 
##### 

Size of blob

<a name="type-property" />

### [type](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L83 "Defined at: src\javascript\file\Blob.js:83") 
##### 

Mime type of blob


## Methods

<a name="slice-method-start0" />

### [slice([start=0])](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L92 "Defined at: src\javascript\file\Blob.js:92") 
##### 



__Arguments__

* **[start=0]** `Number`  


<a name="getSource-method" />

### [getSource()](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L103 "Defined at: src\javascript\file\Blob.js:103") 
##### 

Returns "native" blob object (as it is represented in connected runtime) or null if not found

<a name="destroy-method" />

### [destroy()](/moxiecode/moxie/blob/master/src\javascript\file\Blob.js#L155 "Defined at: src\javascript\file\Blob.js:155") 
##### 

Destroy Blob and free any resources it was using


