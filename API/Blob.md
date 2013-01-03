# Blob(ruid, blob)
_Defined at: [src/javascript/core/FileAPI.js:18](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L18)_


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
_Defined at: [src/javascript/core/FileAPI.js:33](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L33)_


Unique id of the component

---------------------------------------

<a name="ruid" />
### ruid
_Defined at: [src/javascript/core/FileAPI.js:41](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L41)_


Unique id of the connected runtime, if falsy, then runtime will have to be initialized 
before this Blob can be used, modified or sent

---------------------------------------

<a name="size" />
### size
_Defined at: [src/javascript/core/FileAPI.js:50](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L50)_


Size of blob

---------------------------------------

<a name="type" />
### type
_Defined at: [src/javascript/core/FileAPI.js:59](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L59)_


Mime type of blob

---------------------------------------


## Methods

<a name="slice" />
### slice([start=0])
_Defined at: [src/javascript/core/FileAPI.js:68](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L68)_


undefined

__Arguments__

* **[start=0]** _(Number)_ 

---------------------------------------

<a name="getSource" />
### getSource
_Defined at: [src/javascript/core/FileAPI.js:77](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L77)_


Returns "native" blob object (as it is represented in connected runtime) or null if not found

---------------------------------------

<a name="destroy" />
### destroy
_Defined at: [src/javascript/core/FileAPI.js:118](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L118)_


Destroy Blob and free any resources it was using

---------------------------------------


