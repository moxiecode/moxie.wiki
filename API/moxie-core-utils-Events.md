_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.core.utils.Events_

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
	* [addEvent(obj, name, callback, [key])](#addEvent-method-objnamecallbackkey) `static` 
	* [removeEvent(obj, name, [callback])](#removeEvent-method-objnamecallback) `static` 
	* [removeAllEvents(obj, [key])](#removeAllEvents-method-objkey) `static` 

## Methods

<a name="addEvent-method-objnamecallbackkey" />

### [addEvent(obj, name, callback, [key])](/moxiecode/moxie/blob/master/src\javascript\core\utils\Events.js#L31 "Defined at: src\javascript\core\utils\Events.js:31") `static`
##### 

Adds an event handler to the specified object and store reference to the handler
in objects internal Plupload registry (@see removeEvent).

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Name to add event listener to.
* **callback** `Function`  
Function to call when event occurs.
* **[key]** `String`  
that might be used to add specifity to the event record.

<a name="removeEvent-method-objnamecallback" />

### [removeEvent(obj, name, [callback])](/moxiecode/moxie/blob/master/src\javascript\core\utils\Events.js#L92 "Defined at: src\javascript\core\utils\Events.js:92") `static`
##### 

Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

__Arguments__

* **obj** `Object`  
DOM element to remove event listener(s) from.
* **name** `String`  
Name of event listener to remove.
* **[callback]** `Function|String`  
might be a callback or unique key to match.

<a name="removeAllEvents-method-objkey" />

### [removeAllEvents(obj, [key])](/moxiecode/moxie/blob/master/src\javascript\core\utils\Events.js#L152 "Defined at: src\javascript\core\utils\Events.js:152") `static`
##### 

Remove all kind of events from the specified object

__Arguments__

* **obj** `Object`  
DOM element to remove event listeners from.
* **[key]** `String`  
unique key to match, when removing events.


