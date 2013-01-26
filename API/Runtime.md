<a name="Runtime" />
### Runtime
_Defined at: [src/javascript/runtime/Runtime.js:21](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L21)_


Common set of methods and properties for every runtime instance

---------------------------------------

## Properties

* [initialized](#initialized)
* [uid](#uid)
* [type](#type)
* [shimid](#shimid)
* [options](#options)
* [order](#order)
* [caps](#caps)

## Methods

* [can](#can)
* [getShimContainer](#getShimContainer)
* [getShim](#getShim)
* [destroy](#destroy)
* [addConstructor](#addConstructor)
* [getInfo](#getInfo)

## Events

* [Init](#Init)

## Properties

<a name="initialized" />
### initialized
_Defined at: [src/javascript/runtime/Runtime.js:40](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L40)_


Specifies whether runtime instance was initialized or not

---------------------------------------

<a name="uid" />
### uid
_Defined at: [src/javascript/runtime/Runtime.js:49](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L49)_


Unique ID of the runtime

---------------------------------------

<a name="type" />
### type
_Defined at: [src/javascript/runtime/Runtime.js:57](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L57)_


Runtime type (e.g. flash, html5, etc)

---------------------------------------

<a name="shimid" />
### shimid
_Defined at: [src/javascript/runtime/Runtime.js:65](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L65)_


id of the DOM container for the runtime (if available)

---------------------------------------

<a name="options" />
### options
_Defined at: [src/javascript/runtime/Runtime.js:73](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L73)_


Runtime initialization options

---------------------------------------

<a name="order" />
### order
_Defined at: [src/javascript/runtime/Runtime.js:254](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L254)_


Default order to try different runtime types

---------------------------------------

<a name="caps" />
### caps
_Defined at: [src/javascript/runtime/Runtime.js:263](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L263)_


Default set of capabilities, which can be redifined later by specific runtime

---------------------------------------


## Methods

<a name="can" />
### can(cap, [value])
_Defined at: [src/javascript/runtime/Runtime.js:81](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L81)_


Checks if the runtime has specific capability

__Arguments__

* **cap** _(String)_ Name of capability to check
* **[value]** _(Mixed)_ If passed, capability should somehow correlate to the value

---------------------------------------

<a name="getShimContainer" />
### getShimContainer
_Defined at: [src/javascript/runtime/Runtime.js:93](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L93)_


Returns container for the runtime as DOM element

---------------------------------------

<a name="getShim" />
### getShim
_Defined at: [src/javascript/runtime/Runtime.js:127](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L127)_


Returns runtime as DOM element (if appropriate)

---------------------------------------

<a name="destroy" />
### destroy
_Defined at: [src/javascript/runtime/Runtime.js:168](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L168)_


Destroys the runtime (removes all events and deletes DOM structures)

---------------------------------------

<a name="addConstructor" />
### addConstructor(type, construct)
_Defined at: [src/javascript/runtime/Runtime.js:215](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L215)_


Register constructor for the Runtime of new (or perhaps modified) type

__Arguments__

* **type** _(String)_ Runtime type (e.g. flash, html5, etc)
* **construct** _(Function)_ Constructor function for the Runtime

---------------------------------------

<a name="getInfo" />
### getInfo(uid)
_Defined at: [src/javascript/runtime/Runtime.js:232](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L232)_


Get info about the runtime (uid, type, capabilities)

__Arguments__

* **uid** _(String)_ Unique identifier of the runtime

---------------------------------------


## Events

<a name="Init" />
### Init
_Defined at: [src/javascript/runtime/Runtime.js:27](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L27)_


Dispatched when runtime is initialized and ready.
Triggers RuntimeInit on a connected component.

---------------------------------------


