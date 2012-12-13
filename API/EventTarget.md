# EventTarget
_Defined at: [src/javascript/core/EventTarget.js:18](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L18)_ 


Parent object for all event dispatching components and objects

## Properties

* [uid](#uid)

## Methods

* [init](#init)
* [addEventListener](#addEventListener)
* [hasEventListener](#hasEventListener)
* [removeEventListener](#removeEventListener)
* [removeAllEventListeners](#removeAllEventListeners)
* [dispatchEvent](#dispatchEvent)

## Properties

<a name="uid" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L30)

Unique id of the event dispatcher, usually overriden by children

---------------------------------------


## Methods

<a name="init" />
### [init](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L38)

Can be called from within a child  in order to acquire uniqie id in automated manner

---------------------------------------

<a name="addEventListener" />
### [addEventListener](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L49)

Register a handler to a specific event dispatched by the object

__Arguments__

* **type** _**(String)**_ Type or basically a name of the event to subscribe to
* **fn** _**(Function)**_ Callback function that will be called when event happens
* **[priority=0]** _**(Number)**_ Priority of the event handler - handlers with higher priorities will be called first
* **[scope=this]** _**(Object)**_ A scope to invoke event handler in

---------------------------------------

<a name="hasEventListener" />
### [hasEventListener](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L83)

Check if any handlers were registered to the specified event

__Arguments__

* **type** _**(String)**_ Type or basically a name of the event to check

---------------------------------------

<a name="removeEventListener" />
### [removeEventListener](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L94)

Unregister the handler from the event, or if former was not specified - unregister all handlers

__Arguments__

* **type** _**(String)**_ Type or basically a name of the event
* **[fn]** _**(Function)**_ Handler to unregister

---------------------------------------

<a name="removeAllEventListeners" />
### [removeAllEventListeners](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L130)

Remove all event handlers from the object

---------------------------------------

<a name="dispatchEvent" />
### [dispatchEvent](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L141)

Dispatch the event

__Arguments__

* **Type** _**(String/Object)**_ of event or event object to dispatch
* **[...]** _**(Mixed)**_ Variable number of arguments to be passed to a handlers

---------------------------------------


