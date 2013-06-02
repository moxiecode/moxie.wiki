## Table of Contents
* [Constructor](#Runtime-method)
* [Properties](#properties)
	* [initialized](#initialized-property) 
	* [uid](#uid-property) 
	* [type](#type-property) 
	* [shimid](#shimid-property) 
	* [clients](#clients-property) 
	* [options](#options-property) 
	* [order](#order-property) `static`
* [Methods](#methods)
	* [can(cap, [value], [refCaps])](#can-capvaluerefCaps-method) 
	* [getMode()](#getMode--method) 
	* [getShimContainer()](#getShimContainer--method) 
	* [getShim()](#getShim--method) 
	* [destroy()](#destroy--method) 
	* [addConstructor(type, construct)](#addConstructor-typeconstruct-method) `static`
	* [getInfo(uid)](#getInfo-uid-method) `static`
	* [can(type, caps)](#can-typecaps-method) `static`
	* [thatCan(caps, [runtimeOrder])](#thatCan-capsruntimeOrder-method) `static`
* [Events](#events)
	* [Init](#Init-event)
	* [Error](#Error-event)

<a name="properties" />
## Properties

<a name="initialized-property" />
### [initialized](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L192 "Defined at: src/javascript/runtime/Runtime.js:192") 

Specifies whether runtime instance was initialized or not

<a name="uid-property" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L201 "Defined at: src/javascript/runtime/Runtime.js:201") 

Unique ID of the runtime

<a name="type-property" />
### [type](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L209 "Defined at: src/javascript/runtime/Runtime.js:209") 

Runtime type (e.g. flash, html5, etc)

<a name="shimid-property" />
### [shimid](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L217 "Defined at: src/javascript/runtime/Runtime.js:217") 

id of the DOM container for the runtime (if available)

<a name="clients-property" />
### [clients](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L225 "Defined at: src/javascript/runtime/Runtime.js:225") 

Number of connected clients. If equal to zero, runtime can be destroyed

<a name="options-property" />
### [options](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L233 "Defined at: src/javascript/runtime/Runtime.js:233") 

Runtime initialization options

<a name="order-property" />
### [order](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L395 "Defined at: src/javascript/runtime/Runtime.js:395") `static`

Default order to try different runtime types


<a name="methods" />
## Methods

<a name="can-capvaluerefCaps-method" />
### [can(cap, [value], [refCaps])](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L241 "Defined at: src/javascript/runtime/Runtime.js:241") 

Checks if the runtime has specific capability

__Arguments__
* **cap** `String`  
Name of capability to check
* **[value]** `Mixed`  
If passed, capability should somehow correlate to the value
* **[refCaps]** `Object`  
Set of capabilities to check the specified cap against (defaults to internal set)

<a name="getMode--method" />
### [getMode()](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L284 "Defined at: src/javascript/runtime/Runtime.js:284") 

Runtime (not native one) may operate in browser or client mode.

<a name="getShimContainer--method" />
### [getShimContainer()](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L295 "Defined at: src/javascript/runtime/Runtime.js:295") 

Returns container for the runtime as DOM element

<a name="getShim--method" />
### [getShim()](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L329 "Defined at: src/javascript/runtime/Runtime.js:329") 

Returns runtime as DOM element (if appropriate)

<a name="destroy--method" />
### [destroy()](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L370 "Defined at: src/javascript/runtime/Runtime.js:370") 

Destroys the runtime (removes all events and deletes DOM structures)

<a name="addConstructor-typeconstruct-method" />
### [addConstructor(type, construct)](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L419 "Defined at: src/javascript/runtime/Runtime.js:419") `static`

Register constructor for the Runtime of new (or perhaps modified) type

__Arguments__
* **type** `String`  
Runtime type (e.g. flash, html5, etc)
* **construct** `Function`  
Constructor for the Runtime type

<a name="getInfo-uid-method" />
### [getInfo(uid)](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L446 "Defined at: src/javascript/runtime/Runtime.js:446") `static`

Get info about the runtime (uid, type, capabilities)

__Arguments__
* **uid** `String`  
Unique identifier of the runtime

<a name="can-typecaps-method" />
### [can(type, caps)](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L467 "Defined at: src/javascript/runtime/Runtime.js:467") `static`

Test the specified runtime for specific capabilities.

__Arguments__
* **type** `String`  
Runtime type (e.g. flash, html5, etc)
* **caps** `String|Object`  
Set of capabilities to check

<a name="thatCan-capsruntimeOrder-method" />
### [thatCan(caps, [runtimeOrder])](/moxiecode/moxie/blob/master/src/javascript/runtime/Runtime.js#L493 "Defined at: src/javascript/runtime/Runtime.js:493") `static`

Figure out a runtime that supports specified capabilities.

__Arguments__
* **caps** `String|Object`  
Set of capabilities to check
* **[runtimeOrder]** `String`  
Comma-separated list of runtimes to check against


<a name="events" />
## Events
<a name="Init-event" />
### Init

Dispatched when runtime is initialized and ready.
Results in RuntimeInit on a connected component.

<a name="Error-event" />
### Error

Dispatched when runtime fails to initialize.
Results in RuntimeError on a connected component.


