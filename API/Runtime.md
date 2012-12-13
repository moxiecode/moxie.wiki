# Runtime
_Defined at: [src/javascript/core/Runtime.js:18_](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L18) 


Common set of methods and properties for every runtime instance

## Properties

* [initialized](#initialized)
* [uid](#uid)
* [type](#type)
* [shimid](#shimid)
* [options](#options)
* [order](#order)
* [caps](#caps)
* [runtimeCaps Reference to runtime's all capabilities](#runtimeCaps Reference to runtime's all capabilities)

## Methods

* [can](#can)
* [getShimContainer](#getShimContainer)
* [getShim](#getShim)
* [exec](#exec)
* [shimExec](#shimExec)
* [destroy](#destroy)
* [registerRuntime](#registerRuntime)
* [getRuntime](#getRuntime)
* [addConstructor](#addConstructor)
* [getInfo](#getInfo)

## Events

* [Init](#Init)

## Properties

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L39)

Specifies whether runtime instance was initialized or not

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L48)

Unique ID of the runtime

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L56)

Runtime type (e.g. flash, html5, etc)

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L64)

id of the DOM container for the runtime (if available)

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L72)

Runtime initialization options

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L252)

Default order to try different runtime types

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L261)

Default set of capabilities, which can be redifined later by specific runtime

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L289)

Transient method, which is invoked internally on a runtime constructor of specific type,
is meant to tell whether the querried runtime has specific capability.

---------------------------------------


## Methods

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L80)

Checks if the runtime has specific capability

__Arguments__

* cap _**(String)**_ Name of capability to check
* value _**(Mixed)**_ If passed, capability should somehow correlate to the value

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L92)

Returns container for the runtime as DOM element

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L126)

Returns runtime as DOM element (if appropriate)

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L137)

Operaional interface that is used by components to invoke specific actions on the runtime
(is invoked in the scope of component)

__Arguments__

*  _**(Mixed)**_ 

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L155)

Invokes a method within the runtime itself (might differ across the runtimes)

__Arguments__

*  _**(Mixed)**_ 

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L168)

Destroys the runtime (removes all events and deletes DOM structures)

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L187)

Registers runtime in private hash

__Arguments__

* uid _**(String)**_ Unique identifier of the runtime
* runtime _**(Runtime)**_ Runtime object to register

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L201)

Retrieves runtime from private hash by it's uid

__Arguments__

* uid _**(String)**_ Unique identifier of the runtime

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L213)

Register constructor for the Runtime of new (or perhaps modified) type

__Arguments__

* type _**(String)**_ Runtime type (e.g. flash, html5, etc)
* construct _**(Function)**_ Constructor function for the Runtime

---------------------------------------

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L231)

Get info about the runtime (uid, type, capabilities)

__Arguments__

* uid _**(String)**_ Unique identifier of the runtime

---------------------------------------


## Events

<a name="%name%" />
### [%name%](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L24)

Dispatched when runtime is initialized and ready. 
Triggers RuntimeInit on a connected component.

---------------------------------------


