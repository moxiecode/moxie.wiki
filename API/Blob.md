# Blob
[_Defined in: src/javascript/core/FileAPI.js:18_](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L18) 


Blob

## Properties

* [uid](#uid)
* [ruid](#ruid)
* [size](#size)
* [type](#type)

## Methods

* [slice](#slice)
* [getSource](#getSource)
* [detach](#detach)
* [isDetached](#isDetached)
* [destroy](#destroy)

## Properties

<a name="uid" />
### uid

Unique id of the component

---------------------------------------

<a name="ruid" />
### ruid

Unique id of the connected runtime, if falsy, then runtime will have to be initialized 
before this Blob can be used, modified or sent

---------------------------------------

<a name="size" />
### size

Size of blob

---------------------------------------

<a name="type" />
### type

Mime type of blob

---------------------------------------


## Methods

<a name="slice" />
### slice



__Arguments__

* start _**(Number)**_ 

---------------------------------------

<a name="getSource" />
### getSource

Returns "native" blob object (as it is represented in connected runtime) or null if not found

---------------------------------------

<a name="detach" />
### detach

Detaches blob from any runtime that it depends on and initialize with standalone value

__Arguments__

* data _**(DOMString)**_ Standalone value

---------------------------------------

<a name="isDetached" />
### isDetached

Checks if blob is standalone (detached of any runtime)

---------------------------------------

<a name="destroy" />
### destroy

Destroy Blob and free any resources it was using

---------------------------------------


