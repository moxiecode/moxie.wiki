# Runtime
_Defined at: [src/javascript/core/Runtime.js:18](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L18)_ 


Common set of methods and properties for every runtime instance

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
### [initialized](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L39)

Specifies whether runtime instance was initialized or not

---------------------------------------

<a name="uid" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L48)

Unique ID of the runtime

---------------------------------------

<a name="type" />
### [type](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L56)

Runtime type (e.g. flash, html5, etc)

---------------------------------------

<a name="shimid" />
### [shimid](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L64)

id of the DOM container for the runtime (if available)

---------------------------------------

<a name="options" />
### [options](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L72)

Runtime initialization options

---------------------------------------

<a name="order" />
### [order](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L252)

Default order to try different runtime types

---------------------------------------

<a name="caps" />
### [caps](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L261)

Default set of capabilities, which can be redifined later by specific runtime

---------------------------------------


## Methods

<a name="can" />
### [can](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L80)

Checks if the runtime has specific capability

__Arguments__

* **cap** _**(String)**_ Name of capability to check
* **[value]** _**(Mixed)**_ If passed, capability should somehow correlate to the value

---------------------------------------

<a name="getShimContainer" />
### [getShimContainer](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L92)

Returns container for the runtime as DOM element

---------------------------------------

<a name="getShim" />
### [getShim](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L126)

Returns runtime as DOM element (if appropriate)

---------------------------------------

<a name="destroy" />
### [destroy](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L168)

Destroys the runtime (removes all events and deletes DOM structures)

---------------------------------------

<a name="addConstructor" />
### [addConstructor](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L213)

Register constructor for the Runtime of new (or perhaps modified) type

__Arguments__

* **type** _**(String)**_ Runtime type (e.g. flash, html5, etc)
* **construct** _**(Function)**_ Constructor function for the Runtime

---------------------------------------

<a name="getInfo" />
### [getInfo](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L231)

Get info about the runtime (uid, type, capabilities)

__Arguments__

* **uid** _**(String)**_ Unique identifier of the runtime

---------------------------------------


## Events

<a name="Init" />
### [Init](/moxiecode/moxie/blob/master/src/javascript/core/Runtime.js#L24)

Dispatched when runtime is initialized and ready. 
Triggers RuntimeInit on a connected component.

---------------------------------------


