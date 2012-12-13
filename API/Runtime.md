# Runtime
[_Defined in: src/javascript/core/Runtime.js:18_](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L18) 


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

<a name="initialized" />
### initialized

Specifies whether runtime instance was initialized or not

---------------------------------------

<a name="uid" />
### uid

Unique ID of the runtime

---------------------------------------

<a name="type" />
### type

Runtime type (e.g. flash, html5, etc)

---------------------------------------

<a name="shimid" />
### shimid

id of the DOM container for the runtime (if available)

---------------------------------------

<a name="options" />
### options

Runtime initialization options

---------------------------------------

<a name="order" />
### order

Default order to try different runtime types

---------------------------------------

<a name="caps" />
### caps

Default set of capabilities, which can be redifined later by specific runtime

---------------------------------------

<a name="runtimeCaps Reference to runtime's all capabilities" />
### runtimeCaps Reference to runtime's all capabilities

Transient method, which is invoked internally on a runtime constructor of specific type,
is meant to tell whether the querried runtime has specific capability.

---------------------------------------


## Methods

<a name="can" />
### can

Checks if the runtime has specific capability

__Arguments__

* cap _**(String)**_ Name of capability to check
* value _**(Mixed)**_ If passed, capability should somehow correlate to the value

---------------------------------------

<a name="getShimContainer" />
### getShimContainer

Returns container for the runtime as DOM element

---------------------------------------

<a name="getShim" />
### getShim

Returns runtime as DOM element (if appropriate)

---------------------------------------

<a name="exec" />
### exec

Operaional interface that is used by components to invoke specific actions on the runtime
(is invoked in the scope of component)

__Arguments__

*  _**(Mixed)**_ 

---------------------------------------

<a name="shimExec" />
### shimExec

Invokes a method within the runtime itself (might differ across the runtimes)

__Arguments__

*  _**(Mixed)**_ 

---------------------------------------

<a name="destroy" />
### destroy

Destroys the runtime (removes all events and deletes DOM structures)

---------------------------------------

<a name="registerRuntime" />
### registerRuntime

Registers runtime in private hash

__Arguments__

* uid _**(String)**_ Unique identifier of the runtime
* runtime _**(Runtime)**_ Runtime object to register

---------------------------------------

<a name="getRuntime" />
### getRuntime

Retrieves runtime from private hash by it's uid

__Arguments__

* uid _**(String)**_ Unique identifier of the runtime

---------------------------------------

<a name="addConstructor" />
### addConstructor

Register constructor for the Runtime of new (or perhaps modified) type

__Arguments__

* type _**(String)**_ Runtime type (e.g. flash, html5, etc)
* construct _**(Function)**_ Constructor function for the Runtime

---------------------------------------

<a name="getInfo" />
### getInfo

Get info about the runtime (uid, type, capabilities)

__Arguments__

* uid _**(String)**_ Unique identifier of the runtime

---------------------------------------


## Events

<a name="Init" />
### Init

Dispatched when runtime is initialized and ready. 
Triggers RuntimeInit on a connected component.

---------------------------------------


