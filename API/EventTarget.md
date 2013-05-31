## Table of Contents
* [Constructor](#EventTarget-method)
* [Properties](#properties)
	* [uid](#uid-property)
* [Methods](#methods)
	* [get(id)](#get-method)
	* [hasClass(obj, name)](#hasClass-method)
	* [addClass(obj, name)](#addClass-method)
	* [removeClass(obj, name)](#removeClass-method)
	* [getStyle(obj, name)](#getStyle-method)
	* [getPos(node, root)](#getPos-method)
	* [getSize(node)](#getSize-method)
	* [utf8_encode(str)](#utf8_encode-method)
	* [utf8_decode(str)](#utf8_decode-method)
	* [atob(data)](#atob-method)
	* [btoa(data)](#btoa-method)
	* [addEvent(obj, name, callback, (optional))](#addEvent-method)
	* [removeEvent(obj, name, (optional))](#removeEvent-method)
	* [removeAllEvents(obj, (optional))](#removeAllEvents-method)
	* [defineProperty(obj, prop, desc)](#defineProperty-method)
	* [defineGetter(obj, prop, desc)](#defineGetter-method)
	* [defineSetter(obj, prop, desc)](#defineSetter-method)
	* [parseUrl(str)](#parseUrl-method)
	* [resolveUrl(url)](#resolveUrl-method)
	* [hasSameOrigin(url)](#hasSameOrigin-method)
	* [init()](#init-method)
	* [addEventListener(type, fn, [priority=0], [scope=this])](#addEventListener-method)
	* [hasEventListener(type)](#hasEventListener-method)
	* [removeEventListener(type, [fn])](#removeEventListener-method)
	* [removeAllEventListeners()](#removeAllEventListeners-method)
	* [dispatchEvent(Type, [...])](#dispatchEvent-method)

## Constructor
<a name="EventTarget-method" />
### [EventTarget()](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L15 "Defined at: src/javascript/core/EventTarget.js:15")

Parent object for all event dispatching components and objects

<a name="properties" />
## Properties

<a name="uid-property" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L27 "Defined at: src/javascript/core/EventTarget.js:27")

Unique id of the event dispatcher, usually overriden by children


<a name="methods" />
## Methods

<a name="get-method" />
### [get(id)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L13 "Defined at: src/javascript/core/utils/Dom.js:13")

Get DOM Element by it's id.

__Arguments__
* **id** `String`  
Identifier of the DOM Element

<a name="hasClass-method" />
### [hasClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L28 "Defined at: src/javascript/core/utils/Dom.js:28")

Checks if specified DOM element has specified class.

__Arguments__
* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-method" />
### [addClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L48 "Defined at: src/javascript/core/utils/Dom.js:48")

Adds specified className to specified DOM element.

__Arguments__
* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-method" />
### [removeClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L62 "Defined at: src/javascript/core/utils/Dom.js:62")

Removes specified className from specified DOM element.

__Arguments__
* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-method" />
### [getStyle(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L78 "Defined at: src/javascript/core/utils/Dom.js:78")

Returns a given computed style of a DOM element.

__Arguments__
* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="getPos-method" />
### [getPos(node, root)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L95 "Defined at: src/javascript/core/utils/Dom.js:95")

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__
* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-method" />
### [getSize(node)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L158 "Defined at: src/javascript/core/utils/Dom.js:158")

Returns the size of the specified node in pixels.

__Arguments__
* **node** `Node`  
Node to get the size of.

<a name="utf8_encode-method" />
### [utf8_encode(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L13 "Defined at: src/javascript/core/utils/Encode.js:13")

Encode string with UTF-8

__Arguments__
* **str** `String`  
String to encode

<a name="utf8_decode-method" />
### [utf8_decode(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L25 "Defined at: src/javascript/core/utils/Encode.js:25")

Decode UTF-8 encoded string

__Arguments__
* **str** `String`  
String to decode

<a name="atob-method" />
### [atob(data)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L37 "Defined at: src/javascript/core/utils/Encode.js:37")

Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js

__Arguments__
* **data** `String`  
String to decode

<a name="btoa-method" />
### [btoa(data)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L106 "Defined at: src/javascript/core/utils/Encode.js:106")

Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js

__Arguments__
* **data** `String`  
String to encode

<a name="addEvent-method" />
### [addEvent(obj, name, callback, (optional))](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L25 "Defined at: src/javascript/core/utils/Events.js:25")

Adds an event handler to the specified object and store reference to the handler
in objects internal Plupload registry (@see removeEvent).

__Arguments__
* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Name to add event listener to.
* **callback** `Function`  
Function to call when event occurs.
* **(optional)** `String`  
key that might be used to add specifity to the event record.

<a name="removeEvent-method" />
### [removeEvent(obj, name, (optional))](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L89 "Defined at: src/javascript/core/utils/Events.js:89")

Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

__Arguments__
* **obj** `Object`  
DOM element to remove event listener(s) from.
* **name** `String`  
Name of event listener to remove.
* **(optional)** `Function|String`  
might be a callback or unique key to match.

<a name="removeAllEvents-method" />
### [removeAllEvents(obj, (optional))](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L159 "Defined at: src/javascript/core/utils/Events.js:159")

Remove all kind of events from the specified object

__Arguments__
* **obj** `Object`  
DOM element to remove event listeners from.
* **(optional)** `String`  
unique key to match, when removing events.

<a name="defineProperty-method" />
### [defineProperty(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L15 "Defined at: src/javascript/core/utils/Extra.js:15")

Defines property with specified descriptor on an object

__Arguments__
* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="defineGetter-method" />
### [defineGetter(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L36 "Defined at: src/javascript/core/utils/Extra.js:36")

Defines getter for the property

__Arguments__
* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="defineSetter-method" />
### [defineSetter(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L49 "Defined at: src/javascript/core/utils/Extra.js:49")

Defines setter for the property

__Arguments__
* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="parseUrl-method" />
### [parseUrl(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L12 "Defined at: src/javascript/core/utils/Url.js:12")

Parse url into separate components and fill in absent parts with parts from current url,
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js

__Arguments__
* **str** `String`  
Url to parse (defaults to empty string if undefined)

<a name="resolveUrl-method" />
### [resolveUrl(url)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L70 "Defined at: src/javascript/core/utils/Url.js:70")

Resolve url - among other things will turn relative url to absolute

__Arguments__
* **url** `String`  
Either absolute or relative

<a name="hasSameOrigin-method" />
### [hasSameOrigin(url)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L89 "Defined at: src/javascript/core/utils/Url.js:89")

Check if specified url has the same origin as the current document

__Arguments__
* **url** `String|Object`  


<a name="init-method" />
### [init()](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L35 "Defined at: src/javascript/core/EventTarget.js:35")

Can be called from within a child  in order to acquire uniqie id in automated manner

<a name="addEventListener-method" />
### [addEventListener(type, fn, [priority=0], [scope=this])](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L46 "Defined at: src/javascript/core/EventTarget.js:46")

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

<a name="hasEventListener-method" />
### [hasEventListener(type)](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L80 "Defined at: src/javascript/core/EventTarget.js:80")

Check if any handlers were registered to the specified event

__Arguments__
* **type** `String`  
Type or basically a name of the event to check

<a name="removeEventListener-method" />
### [removeEventListener(type, [fn])](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L91 "Defined at: src/javascript/core/EventTarget.js:91")

Unregister the handler from the event, or if former was not specified - unregister all handlers

__Arguments__
* **type** `String`  
Type or basically a name of the event
* **[fn]** `Function`  
Handler to unregister

<a name="removeAllEventListeners-method" />
### [removeAllEventListeners()](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L127 "Defined at: src/javascript/core/EventTarget.js:127")

Remove all event handlers from the object

<a name="dispatchEvent-method" />
### [dispatchEvent(Type, [...])](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L138 "Defined at: src/javascript/core/EventTarget.js:138")

Dispatch the event

__Arguments__
* **Type** `String/Object`  
of event or event object to dispatch
* **[...]** `Mixed`  
Variable number of arguments to be passed to a handlers


