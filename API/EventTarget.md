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

## Events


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

---------------------------------------

<a name="hasEventListener" />
### hasEventListener

Check if any handlers were registered to the specified event

---------------------------------------

<a name="removeEventListener" />
### removeEventListener

Unregister the handler from the event, or if former was not specified - unregister all handlers

---------------------------------------

<a name="removeAllEventListeners" />
### removeAllEventListeners

Remove all event handlers from the object

---------------------------------------

<a name="dispatchEvent" />
### dispatchEvent

Dispatch the event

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


## Events


