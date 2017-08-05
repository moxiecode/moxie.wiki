_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.core.EventTarget_

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [uid](#uid-property)  
* [Methods](#methods)
	* [init()](#init-method)  
	* [addEventListener(type, fn, [priority=0], [scope=this])](#addEventListener-method-typefnpriority0scopethis)  
	* [hasEventListener([type])](#hasEventListener-method-type)  
	* [removeEventListener(type, [fn])](#removeEventListener-method-typefn)  
	* [removeAllEventListeners()](#removeAllEventListeners-method)  
	* [dispatchEvent(Type, [...])](#dispatchEvent-method-Type)  
	* [bindOnce(type, fn, [priority=0], [scope=this])](#bindOnce-method-typefnpriority0scopethis)  

## Constructor
<a name="Constructor-method" />

### [moxie/core/EventTarget()](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L20 "Defined at: src\javascript\core\EventTarget.js:20") 

Parent object for all event dispatching components and objects

## Properties

<a name="uid-property" />

### [uid](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L27 "Defined at: src\javascript\core\EventTarget.js:27") 
##### 

Unique id of the event dispatcher, usually overriden by children


## Methods

<a name="init-method" />

### [init()](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L39 "Defined at: src\javascript\core\EventTarget.js:39") 
##### 

Can be called from within a child  in order to acquire uniqie id in automated manner

<a name="addEventListener-method-typefnpriority0scopethis" />

### [addEventListener(type, fn, [priority=0], [scope=this])](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L50 "Defined at: src\javascript\core\EventTarget.js:50") 
##### 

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

### [hasEventListener([type])](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L89 "Defined at: src\javascript\core\EventTarget.js:89") 
##### 

Check if any handlers were registered to the specified event

__Arguments__

* **[type]** `String`  
Type or basically a name of the event to check

<a name="removeEventListener-method-typefn" />

### [removeEventListener(type, [fn])](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L107 "Defined at: src\javascript\core\EventTarget.js:107") 
##### 

Unregister the handler from the event, or if former was not specified - unregister all handlers

__Arguments__

* **type** `String`  
Type or basically a name of the event
* **[fn]** `Function`  
Handler to unregister

<a name="removeAllEventListeners-method" />

### [removeAllEventListeners()](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L153 "Defined at: src\javascript\core\EventTarget.js:153") 
##### 

Remove all event handlers from the object

<a name="dispatchEvent-method-Type" />

### [dispatchEvent(Type, [...])](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L164 "Defined at: src\javascript\core\EventTarget.js:164") 
##### 

Dispatch the event

__Arguments__

* **Type** `String/Object`  
of event or event object to dispatch
* **[...]** `Mixed`  
Variable number of arguments to be passed to a handlers

<a name="bindOnce-method-typefnpriority0scopethis" />

### [bindOnce(type, fn, [priority=0], [scope=this])](/moxiecode/moxie/blob/master/src\javascript\core\EventTarget.js#L248 "Defined at: src\javascript\core\EventTarget.js:248") 
##### 

Register a handler to the event type that will run only once

__Arguments__

* **type** `String`  
Type or basically a name of the event to subscribe to
* **fn** `Function`  
Callback function that will be called when event happens
* **[priority=0]** `Number`  
Priority of the event handler - handlers with higher priorities will be called first
* **[scope=this]** `Object`  
A scope to invoke event handler in


