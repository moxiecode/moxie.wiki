# Blob(ruid, blob)
_Defined at: [src/javascript/file/Blob.js:21](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L21)_


undefined

__Arguments__

* **ruid** _(String)_ Unique id of the runtime, to which this blob belongs to
* **blob** _(Object)_ Object "Native" blob object, as it is represented in the runtime

## Properties

* [uid](#uid)
* [ruid](#ruid)
* [size](#size)
* [type](#type)

## Methods

* [slice](#slice)
* [getSource](#getSource)
* [destroy](#destroy)

## Properties

<a name="uid" />
### uid
_Defined at: [src/javascript/file/Blob.js:59](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L59)_


Unique id of the component

---------------------------------------

<a name="ruid" />
### ruid
_Defined at: [src/javascript/file/Blob.js:67](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L67)_


Unique id of the connected runtime, if falsy, then runtime will have to be initialized 
before this Blob can be used, modified or sent

---------------------------------------

<a name="size" />
### size
_Defined at: [src/javascript/file/Blob.js:76](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L76)_


Size of blob

---------------------------------------

<a name="type" />
### type
_Defined at: [src/javascript/file/Blob.js:85](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L85)_


Mime type of blob

---------------------------------------


## Methods

<a name="slice" />
### slice([start=0])
_Defined at: [src/javascript/file/Blob.js:94](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L94)_


undefined

__Arguments__

* **[start=0]** _(Number)_ 

---------------------------------------

<a name="getSource" />
### getSource
_Defined at: [src/javascript/file/Blob.js:105](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L105)_


Returns "native" blob object (as it is represented in connected runtime) or null if not found

---------------------------------------

<a name="destroy" />
### destroy
_Defined at: [src/javascript/file/Blob.js:146](/moxiecode/moxie/blob/master/src/javascript/file/Blob.js#L146)_


Destroy Blob and free any resources it was using

---------------------------------------


