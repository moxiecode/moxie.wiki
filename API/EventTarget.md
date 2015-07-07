_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [uid](#uid-property) 
* [Methods](#methods)
	* [init()](#init-method) 
	* [addEventListener(type, fn, [priority=0], [scope=this])](#addEventListener-method-typefnpriority0scopethis) 
	* [hasEventListener(type)](#hasEventListener-method-type) 
	* [removeEventListener(type, [fn])](#removeEventListener-method-typefn) 
	* [removeAllEventListeners()](#removeAllEventListeners-method) 
	* [dispatchEvent(Type, [...])](#dispatchEvent-method-Type) 

## Constructor
<a name="Constructor-method" />
### [EventTarget()](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L16 "Defined at: src/javascript/core/EventTarget.js:16") 

Parent object for all event dispatching components and objects

<a name="properties" />
## Properties

<a name="uid-property" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L28 "Defined at: src/javascript/core/EventTarget.js:28") 

Unique id of the event dispatcher, usually overriden by children


<a name="methods" />
## Methods

<a name="init-method" />
### [init()](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L36 "Defined at: src/javascript/core/EventTarget.js:36") 

Can be called from within a child  in order to acquire uniqie id in automated manner

<a name="addEventListener-method-typefnpriority0scopethis" />
### [addEventListener(type, fn, [priority=0], [scope=this])](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L47 "Defined at: src/javascript/core/EventTarget.js:47") 

Register a handler to a specific event dispatched by the object

__Arguments__

* **type** `String`  
Type or basically a name of the event to subscribe to
* **fn** `Function`  
Callback function that will be called when event happens
* **[priority=0]** `Number`  
Priority of the event handler - handlers with higher priorities will be called first
* **[scope=this]** `Object`  
A scope to invoke event handler in

<a name="hasEventListener-method-type" />
### [hasEventListener(type)](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L86 "Defined at: src/javascript/core/EventTarget.js:86") 

Check if any handlers were registered to the specified event

__Arguments__

* **type** `String`  
Type or basically a name of the event to check

<a name="removeEventListener-method-typefn" />
### [removeEventListener(type, [fn])](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L97 "Defined at: src/javascript/core/EventTarget.js:97") 

Unregister the handler from the event, or if former was not specified - unregister all handlers

__Arguments__

* **type** `String`  
Type or basically a name of the event
* **[fn]** `Function`  
Handler to unregister

<a name="removeAllEventListeners-method" />
### [removeAllEventListeners()](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L133 "Defined at: src/javascript/core/EventTarget.js:133") 

Remove all event handlers from the object

<a name="dispatchEvent-method-Type" />
### [dispatchEvent(Type, [...])](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L144 "Defined at: src/javascript/core/EventTarget.js:144") 

Dispatch the event

__Arguments__

* **Type** `String/Object`  
of event or event object to dispatch
* **[...]** `Mixed`  
Variable number of arguments to be passed to a handlers


