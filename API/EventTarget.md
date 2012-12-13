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
* [bind](#bind)
* [unbind](#unbind)
* [unbindAll](#unbindAll)
* [trigger](#trigger)
* [convertEventPropsToHandlers](#convertEventPropsToHandlers)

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

* type _**(String)**_ Type or basically a name of the event to subscribe to
* fn _**(Function)**_ Callback function that will be called when event happens
* priority _**(Number)**_ Priority of the event handler - handlers with higher priorities will be called first
* scope _**(Object)**_ A scope to invoke event handler in

---------------------------------------

<a name="hasEventListener" />
### [hasEventListener](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L83)

Check if any handlers were registered to the specified event

__Arguments__

* type _**(String)**_ Type or basically a name of the event to check

---------------------------------------

<a name="removeEventListener" />
### [removeEventListener](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L94)

Unregister the handler from the event, or if former was not specified - unregister all handlers

__Arguments__

* type _**(String)**_ Type or basically a name of the event
* fn _**(Function)**_ Handler to unregister

---------------------------------------

<a name="removeAllEventListeners" />
### [removeAllEventListeners](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L130)

Remove all event handlers from the object

---------------------------------------

<a name="dispatchEvent" />
### [dispatchEvent](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L141)

Dispatch the event

__Arguments__

* Type _**(String/Object)**_ of event or event object to dispatch
*  _**(Mixed)**_ Variable number of arguments to be passed to a handlers

---------------------------------------

<a name="bind" />
### [bind](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L218)

Alias for addEventListener

---------------------------------------

<a name="unbind" />
### [unbind](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L227)

Alias for removeEventListener

---------------------------------------

<a name="unbindAll" />
### [unbindAll](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L236)

Alias for removeAllEventListeners

---------------------------------------

<a name="trigger" />
### [trigger](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L245)

Alias for dispatchEvent

---------------------------------------

<a name="convertEventPropsToHandlers" />
### [convertEventPropsToHandlers](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L255)

Converts properties of on[event] type to corresponding event handlers, 
is used to avoid extra hassle around the process of calling them back

---------------------------------------


