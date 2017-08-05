_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.runtime.Runtime_

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [initialized](#initialized-property)  
	* [uid](#uid-property)  
	* [type](#type-property)  
	* [shimid](#shimid-property)  
	* [clients](#clients-property)  
	* [options](#options-property)  
	* [order](#order-property) `static` 
* [Methods](#methods)
	* [can(cap, [value], [refCaps])](#can-method-capvaluerefCaps)  
	* [getShimContainer()](#getShimContainer-method)  
	* [getShim()](#getShim-method)  
	* [destroy()](#destroy-method)  
	* [addConstructor(type, construct)](#addConstructor-method-typeconstruct) `static` 
	* [getInfo(uid)](#getInfo-method-uid) `static` 
	* [parseCaps(capStr)](#parseCaps-method-capStr) `static` 
	* [can(type, caps)](#can-method-typecaps) `static` 
	* [thatCan(caps, [runtimeOrder])](#thatCan-method-capsruntimeOrder) `static` 
	* [getMode(modeCaps, [requiredCaps], [defaultMode='browser'])](#getMode-method-modeCapsrequiredCapsdefaultModebrowser) `static` 
	* [getGlobalEventTarget()](#getGlobalEventTarget-method) `static` 
* [Events](#events)
	* [Init](#Init-event) 
	* [Error](#Error-event) 

## Properties

<a name="initialized-property" />

### [initialized](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L163 "Defined at: src\javascript\runtime\Runtime.js:163") 
##### 

Specifies whether runtime instance was initialized or not

<a name="uid-property" />

### [uid](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L172 "Defined at: src\javascript\runtime\Runtime.js:172") 
##### 

Unique ID of the runtime

<a name="type-property" />

### [type](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L180 "Defined at: src\javascript\runtime\Runtime.js:180") 
##### 

Runtime type (e.g. flash, html5, etc)

<a name="shimid-property" />

### [shimid](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L197 "Defined at: src\javascript\runtime\Runtime.js:197") 
##### 

id of the DOM container for the runtime (if available)

<a name="clients-property" />

### [clients](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L205 "Defined at: src\javascript\runtime\Runtime.js:205") 
##### 

Number of connected clients. If equal to zero, runtime can be destroyed

<a name="options-property" />

### [options](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L213 "Defined at: src\javascript\runtime\Runtime.js:213") 
##### 

Runtime initialization options

<a name="order-property" />

### [order](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L363 "Defined at: src\javascript\runtime\Runtime.js:363") `static`
##### 

Default order to try different runtime types


## Methods

<a name="can-method-capvaluerefCaps" />

### [can(cap, [value], [refCaps])](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L221 "Defined at: src\javascript\runtime\Runtime.js:221") 
##### 

Checks if the runtime has specific capability

__Arguments__

* **cap** `String`  
Name of capability to check
* **[value]** `Mixed`  
If passed, capability should somehow correlate to the value
* **[refCaps]** `Object`  
Set of capabilities to check the specified cap against (defaults to internal set)

<a name="getShimContainer-method" />

### [getShimContainer()](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L255 "Defined at: src\javascript\runtime\Runtime.js:255") 
##### 

Returns container for the runtime as DOM element

<a name="getShim-method" />

### [getShim()](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L289 "Defined at: src\javascript\runtime\Runtime.js:289") 
##### 

Returns runtime as DOM element (if appropriate)

<a name="destroy-method" />

### [destroy()](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L330 "Defined at: src\javascript\runtime\Runtime.js:330") 
##### 

Destroys the runtime (removes all events and deletes DOM structures)

<a name="addConstructor-method-typeconstruct" />

### [addConstructor(type, construct)](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L387 "Defined at: src\javascript\runtime\Runtime.js:387") `static`
##### 

Register constructor for the Runtime of new (or perhaps modified) type

__Arguments__

* **type** `String`  
Runtime type (e.g. flash, html5, etc)
* **construct** `Function`  
Constructor for the Runtime type

<a name="getInfo-method-uid" />

### [getInfo(uid)](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L414 "Defined at: src\javascript\runtime\Runtime.js:414") `static`
##### 

Get info about the runtime (uid, type, capabilities)

__Arguments__

* **uid** `String`  
Unique identifier of the runtime

<a name="parseCaps-method-capStr" />

### [parseCaps(capStr)](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L439 "Defined at: src\javascript\runtime\Runtime.js:439") `static`
##### 

Convert caps represented by a comma-separated string to the object representation.

__Arguments__

* **capStr** `String`  
Comma-separated list of capabilities

<a name="can-method-typecaps" />

### [can(type, caps)](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L461 "Defined at: src\javascript\runtime\Runtime.js:461") `static`
##### 

Test the specified runtime for specific capabilities.

__Arguments__

* **type** `String`  
Runtime type (e.g. flash, html5, etc)
* **caps** `String|Object`  
Set of capabilities to check

<a name="thatCan-method-capsruntimeOrder" />

### [thatCan(caps, [runtimeOrder])](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L487 "Defined at: src\javascript\runtime\Runtime.js:487") `static`
##### 

Figure out a runtime that supports specified capabilities.

__Arguments__

* **caps** `String|Object`  
Set of capabilities to check
* **[runtimeOrder]** `String`  
Comma-separated list of runtimes to check against

<a name="getMode-method-modeCapsrequiredCapsdefaultModebrowser" />

### [getMode(modeCaps, [requiredCaps], [defaultMode='browser'])](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L507 "Defined at: src\javascript\runtime\Runtime.js:507") `static`
##### 

Figure out an operational mode for the specified set of capabilities.

__Arguments__

* **modeCaps** `Object`  
Set of capabilities that depend on particular runtime mode
* **[requiredCaps]** `Object`  
Supplied set of capabilities to find operational mode for
* **[defaultMode='browser']** `String|Boolean`  
Default mode to use

<a name="getGlobalEventTarget-method" />

### [getGlobalEventTarget()](/moxiecode/moxie/blob/master/src\javascript\runtime\Runtime.js#L563 "Defined at: src\javascript\runtime\Runtime.js:563") `static`
##### 

Third party shims (Flash and Silverlight) require global event target against which they
will fire their events. However when moxie is not loaded to global namespace, default
event target is not accessible and we have to create artificial ones.


## Events
<a name="Init-event" />

### Init
##### 

Dispatched when runtime is initialized and ready.
Results in RuntimeInit on a connected component.

<a name="Error-event" />

### Error
##### 

Dispatched when runtime fails to initialize.
Results in RuntimeError on a connected component.


