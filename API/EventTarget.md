# EventTarget
_Defined at: [src/javascript/core/EventTarget.js:18](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L18)_


Parent object for all event dispatching components and objects

## Properties

* [uid](#uid)

## Methods

* [get](#get)
* [hasClass](#hasClass)
* [addClass](#addClass)
* [removeClass](#removeClass)
* [getStyle](#getStyle)
* [getPos](#getPos)
* [getSize](#getSize)
* [utf8_encode](#utf8_encode)
* [utf8_decode](#utf8_decode)
* [atob](#atob)
* [btoa](#btoa)
* [addEvent](#addEvent)
* [removeEvent](#removeEvent)
* [removeAllEvents](#removeAllEvents)
* [defineProperty](#defineProperty)
* [defineGetter](#defineGetter)
* [defineSetter](#defineSetter)
* [parseUrl](#parseUrl)
* [resolveUrl](#resolveUrl)
* [init](#init)
* [addEventListener](#addEventListener)
* [hasEventListener](#hasEventListener)
* [removeEventListener](#removeEventListener)
* [removeAllEventListeners](#removeAllEventListeners)
* [dispatchEvent](#dispatchEvent)

## Properties

<a name="uid" />
### uid
_Defined at: [src/javascript/core/EventTarget.js:30](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L30)_


Unique id of the event dispatcher, usually overriden by children

---------------------------------------


## Methods

<a name="get" />
### get(id)
_Defined at: [src/javascript/core/utils/Dom.js:16](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L16)_


Get DOM Element by it's id.

__Arguments__

* **id** _(String)_ Identifier of the DOM Element

---------------------------------------

<a name="hasClass" />
### hasClass(obj, name)
_Defined at: [src/javascript/core/utils/Dom.js:31](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L31)_


Checks if specified DOM element has specified class.

__Arguments__

* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Class name

---------------------------------------

<a name="addClass" />
### addClass(obj, name)
_Defined at: [src/javascript/core/utils/Dom.js:51](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L51)_


Adds specified className to specified DOM element.

__Arguments__

* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Class name

---------------------------------------

<a name="removeClass" />
### removeClass(obj, name)
_Defined at: [src/javascript/core/utils/Dom.js:65](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L65)_


Removes specified className from specified DOM element.

__Arguments__

* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Class name

---------------------------------------

<a name="getStyle" />
### getStyle(obj, name)
_Defined at: [src/javascript/core/utils/Dom.js:81](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L81)_


Returns a given computed style of a DOM element.

__Arguments__

* **obj** _(Object)_ DOM element like object.
* **name** _(String)_ Style you want to get from the DOM element

---------------------------------------

<a name="getPos" />
### getPos(node, root)
_Defined at: [src/javascript/core/utils/Dom.js:98](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L98)_


Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* **node** _(Element)_ HTML element or element id to get x, y position from.
* **root** _(Element)_ Optional root element to stop calculations at.

---------------------------------------

<a name="getSize" />
### getSize(node)
_Defined at: [src/javascript/core/utils/Dom.js:161](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L161)_


Returns the size of the specified node in pixels.

__Arguments__

* **node** _(Node)_ Node to get the size of.

---------------------------------------

<a name="utf8_encode" />
### utf8_encode(str)
_Defined at: [src/javascript/core/utils/Encode.js:16](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L16)_


Encode string with UTF-8

__Arguments__

* **str** _(String)_ String to encode

---------------------------------------

<a name="utf8_decode" />
### utf8_decode(str)
_Defined at: [src/javascript/core/utils/Encode.js:28](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L28)_


Decode UTF-8 encoded string

__Arguments__

* **str** _(String)_ String to decode

---------------------------------------

<a name="atob" />
### atob(data)
_Defined at: [src/javascript/core/utils/Encode.js:40](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L40)_


Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js

__Arguments__

* **data** _(String)_ String to decode

---------------------------------------

<a name="btoa" />
### btoa(data)
_Defined at: [src/javascript/core/utils/Encode.js:109](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L109)_


Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js

__Arguments__

* **data** _(String)_ String to encode

---------------------------------------

<a name="addEvent" />
### addEvent(obj, name, callback, (optional))
_Defined at: [src/javascript/core/utils/Events.js:28](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L28)_


Adds an event handler to the specified object and store reference to the handler
in objects internal Plupload registry (@see removeEvent).

__Arguments__

* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Name to add event listener to.
* **callback** _(Function)_ Function to call when event occurs.
* **(optional)** _(String)_ key that might be used to add specifity to the event record.

---------------------------------------

<a name="removeEvent" />
### removeEvent(obj, name, (optional))
_Defined at: [src/javascript/core/utils/Events.js:97](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L97)_


Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

__Arguments__

* **obj** _(Object)_ DOM element to remove event listener(s) from.
* **name** _(String)_ Name of event listener to remove.
* **(optional)** _(Function/String)_ might be a callback or unique key to match.

---------------------------------------

<a name="removeAllEvents" />
### removeAllEvents(obj, (optional))
_Defined at: [src/javascript/core/utils/Events.js:167](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L167)_


Remove all kind of events from the specified object

__Arguments__

* **obj** _(Object)_ DOM element to remove event listeners from.
* **(optional)** _(String)_ unique key to match, when removing events.

---------------------------------------

<a name="defineProperty" />
### defineProperty(obj, prop, desc)
_Defined at: [src/javascript/core/utils/Extra.js:18](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L18)_


Defines property with specified descriptor on an object

__Arguments__

* **obj** _(Object)_ Object to add property to
* **prop** _(String)_ Property name
* **desc** _(Object)_ Set of key-value pairs defining descriptor for the property

---------------------------------------

<a name="defineGetter" />
### defineGetter(obj, prop, desc)
_Defined at: [src/javascript/core/utils/Extra.js:39](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L39)_


Defines getter for the property

__Arguments__

* **obj** _(Object)_ Object to add property to
* **prop** _(String)_ Property name
* **desc** _(Object)_ Set of key-value pairs defining descriptor for the property

---------------------------------------

<a name="defineSetter" />
### defineSetter(obj, prop, desc)
_Defined at: [src/javascript/core/utils/Extra.js:52](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L52)_


Defines setter for the property

__Arguments__

* **obj** _(Object)_ Object to add property to
* **prop** _(String)_ Property name
* **desc** _(Object)_ Set of key-value pairs defining descriptor for the property

---------------------------------------

<a name="parseUrl" />
### parseUrl(str)
_Defined at: [src/javascript/core/utils/Url.js:15](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L15)_


Parse url into separate components and fill in absent parts with parts from current url,
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js

__Arguments__

* **str** _(String)_ Url to parse (defaults to empty string if undefined)

---------------------------------------

<a name="resolveUrl" />
### resolveUrl(url)
_Defined at: [src/javascript/core/utils/Url.js:74](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L74)_


Resolve url - among other things will turn relative url to absolute

__Arguments__

* **url** _(String)_ Either absolute or relative

---------------------------------------

<a name="init" />
### init
_Defined at: [src/javascript/core/EventTarget.js:38](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L38)_


Can be called from within a child  in order to acquire uniqie id in automated manner

---------------------------------------

<a name="addEventListener" />
### addEventListener(type, fn, [priority=0], [scope=this])
_Defined at: [src/javascript/core/EventTarget.js:49](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L49)_


Register a handler to a specific event dispatched by the object

__Arguments__

* **type** _(String)_ Type or basically a name of the event to subscribe to
* **fn** _(Function)_ Callback function that will be called when event happens
* **[priority=0]** _(Number)_ Priority of the event handler - handlers with higher priorities will be called first
* **[scope=this]** _(Object)_ A scope to invoke event handler in

---------------------------------------

<a name="hasEventListener" />
### hasEventListener(type)
_Defined at: [src/javascript/core/EventTarget.js:84](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L84)_


Check if any handlers were registered to the specified event

__Arguments__

* **type** _(String)_ Type or basically a name of the event to check

---------------------------------------

<a name="removeEventListener" />
### removeEventListener(type, [fn])
_Defined at: [src/javascript/core/EventTarget.js:95](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L95)_


Unregister the handler from the event, or if former was not specified - unregister all handlers

__Arguments__

* **type** _(String)_ Type or basically a name of the event
* **[fn]** _(Function)_ Handler to unregister

---------------------------------------

<a name="removeAllEventListeners" />
### removeAllEventListeners
_Defined at: [src/javascript/core/EventTarget.js:131](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L131)_


Remove all event handlers from the object

---------------------------------------

<a name="dispatchEvent" />
### dispatchEvent(Type, [...])
_Defined at: [src/javascript/core/EventTarget.js:142](/moxiecode/moxie/blob/master/src/javascript/core/EventTarget.js#L142)_


Dispatch the event

__Arguments__

* **Type** _(String/Object)_ of event or event object to dispatch
* **[...]** _(Mixed)_ Variable number of arguments to be passed to a handlers

---------------------------------------


