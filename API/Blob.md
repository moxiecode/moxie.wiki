# Blob(ruid, blob)
_Defined at: [src/javascript/core/FileAPI.js:18](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L18)_


Blob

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
_Defined at: [src/javascript/core/FileAPI.js:35](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L35)_


Unique id of the component

---------------------------------------

<a name="ruid" />
### ruid
_Defined at: [src/javascript/core/FileAPI.js:43](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L43)_


Unique id of the connected runtime, if falsy, then runtime will have to be initialized 
before this Blob can be used, modified or sent

---------------------------------------

<a name="size" />
### size
_Defined at: [src/javascript/core/FileAPI.js:52](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L52)_


Size of blob

---------------------------------------

<a name="type" />
### type
_Defined at: [src/javascript/core/FileAPI.js:61](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L61)_


Mime type of blob

---------------------------------------


## Methods

<a name="slice" />
### slice([start=0])
_Defined at: [src/javascript/core/FileAPI.js:70](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L70)_


undefined

__Arguments__

* **[start=0]** _(Number)_ 

---------------------------------------

<a name="getSource" />
### getSource
_Defined at: [src/javascript/core/FileAPI.js:79](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L79)_


Returns "native" blob object (as it is represented in connected runtime) or null if not found

---------------------------------------

<a name="destroy" />
### destroy
_Defined at: [src/javascript/core/FileAPI.js:120](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L120)_


Destroy Blob and free any resources it was using

---------------------------------------


