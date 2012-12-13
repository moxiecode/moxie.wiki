# EventTarget
[_Defined in: src/javascript/core/EventTarget.js:18_](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L18) 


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
* [bind](#bind)
* [unbind](#unbind)
* [unbindAll](#unbindAll)
* [trigger](#trigger)
* [convertEventPropsToHandlers](#convertEventPropsToHandlers)

## Properties

<a name="uid" />
### uid

Unique id of the event dispatcher, usually overriden by children

---------------------------------------


## Methods

<a name="init" />
### init

Can be called from within a child  in order to acquire uniqie id in automated manner

---------------------------------------

<a name="addEventListener" />
### addEventListener

Register a handler to a specific event dispatched by the object

__Arguments__

* type _**(String)**_ Type or basically a name of the event to subscribe to
* fn _**(Function)**_ Callback function that will be called when event happens
* priority _**(Number)**_ Priority of the event handler - handlers with higher priorities will be called first
* scope _**(Object)**_ A scope to invoke event handler in

---------------------------------------

<a name="hasEventListener" />
### hasEventListener

Check if any handlers were registered to the specified event

__Arguments__

* type _**(String)**_ Type or basically a name of the event to check

---------------------------------------

<a name="removeEventListener" />
### removeEventListener

Unregister the handler from the event, or if former was not specified - unregister all handlers

__Arguments__

* type _**(String)**_ Type or basically a name of the event
* fn _**(Function)**_ Handler to unregister

---------------------------------------

<a name="removeAllEventListeners" />
### removeAllEventListeners

Remove all event handlers from the object

---------------------------------------

<a name="dispatchEvent" />
### dispatchEvent

Dispatch the event

__Arguments__

* Type _**(String/Object)**_ of event or event object to dispatch
*  _**(Mixed)**_ Variable number of arguments to be passed to a handlers

---------------------------------------

<a name="bind" />
### bind

Alias for addEventListener

---------------------------------------

<a name="unbind" />
### unbind

Alias for removeEventListener

---------------------------------------

<a name="unbindAll" />
### unbindAll

Alias for removeAllEventListeners

---------------------------------------

<a name="trigger" />
### trigger

Alias for dispatchEvent

---------------------------------------

<a name="convertEventPropsToHandlers" />
### convertEventPropsToHandlers

Converts properties of on[event] type to corresponding event handlers, 
is used to avoid extra hassle around the process of calling them back

---------------------------------------


