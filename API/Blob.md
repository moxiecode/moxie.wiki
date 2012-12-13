# Blob
_Defined at: [src/javascript/core/FileAPI.js:18_](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L18) 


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

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L35)

Unique id of the component

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L43)

Unique id of the connected runtime, if falsy, then runtime will have to be initialized 
before this Blob can be used, modified or sent

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L52)

Size of blob

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L61)

Mime type of blob

---------------------------------------


## Methods

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L70)



__Arguments__

* start _**(Number)**_ 

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L79)

Returns "native" blob object (as it is represented in connected runtime) or null if not found

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L93)

Detaches blob from any runtime that it depends on and initialize with standalone value

__Arguments__

* data _**(DOMString)**_ Standalone value

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L109)

Checks if blob is standalone (detached of any runtime)

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/FileAPI.js#L120)

Destroy Blob and free any resources it was using

---------------------------------------


