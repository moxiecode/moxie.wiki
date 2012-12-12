## Properties

* [initialized](#initialized)
* [uid](#uid)
* [type](#type)
* [shimid](#shimid)
* [options](#options)
* [order](#order)
* [caps](#caps)
* [runtime_caps Reference to runtime's all capabilities](#runtime_caps Reference to runtime's all capabilities)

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

<a name="runtime_caps Reference to runtime's all capabilities" />
### runtime_caps Reference to runtime's all capabilities

Transient method, which is invoked internally on a runtime constructor of specific type,
is meant to tell whether the querried runtime has specific capability.

---------------------------------------


## Methods

<a name="can" />
### can

Checks if the runtime has specific capability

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

---------------------------------------

<a name="shimExec" />
### shimExec

Invokes a method within the runtime itself (might differ across the runtimes)

---------------------------------------

<a name="destroy" />
### destroy

Destroys the runtime (removes all events and deletes DOM structures)

---------------------------------------

<a name="registerRuntime" />
### registerRuntime

Registers runtime in private hash

---------------------------------------

<a name="getRuntime" />
### getRuntime

Retrieves runtime from private hash by it's uid

---------------------------------------

<a name="addConstructor" />
### addConstructor

Register constructor for the Runtime of new (or perhaps modified) type

---------------------------------------

<a name="getInfo" />
### getInfo

Get info about the runtime (uid, type, capabilities)

---------------------------------------


## Events

<a name="Init" />
### Init

Dispatched when runtime is initialized and ready. 
Triggers RuntimeInit on a connected component.

---------------------------------------


