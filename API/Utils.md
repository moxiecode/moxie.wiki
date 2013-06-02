## Table of Contents
* [Constructor](#Utils-method)
* [Methods](#methods)
	* [typeOf(o)](#typeOf-o-method)
	* [extend(target, [obj])](#extend-targetobj-method)
	* [each(obj, callback)](#each-objcallback-method)
	* [isEmptyObj(o)](#isEmptyObj-o-method)
	* [inSeries(queue, cb)](#inSeries-queuecb-method)
	* [inArray(needle, array)](#inArray-needlearray-method)
	* [toArray(obj)](#toArray-obj-method)
	* [guid(prefix)](#guid-prefix-method)
	* [trim(str)](#trim-str-method)
	* [parseSizeStr(size)](#parseSizeStr-size-method)
	* [get(id)](#get-id-method)
	* [hasClass(obj, name)](#hasClass-objname-method)
	* [addClass(obj, name)](#addClass-objname-method)
	* [removeClass(obj, name)](#removeClass-objname-method)
	* [getStyle(obj, name)](#getStyle-objname-method)
	* [getPos(node, root)](#getPos-noderoot-method)
	* [getSize(node)](#getSize-node-method)
	* [utf8_encode(str)](#utf8_encode-str-method)
	* [utf8_decode(str)](#utf8_decode-str-method)
	* [atob(data)](#atob-data-method)
	* [btoa(data)](#btoa-data-method)
	* [addEvent(obj, name, callback, (optional))](#addEvent-objnamecallbackoptional-method)
	* [removeEvent(obj, name, (optional))](#removeEvent-objnameoptional-method)
	* [removeAllEvents(obj, (optional))](#removeAllEvents-objoptional-method)
	* [defineProperty(obj, prop, desc)](#defineProperty-objpropdesc-method)
	* [defineGetter(obj, prop, desc)](#defineGetter-objpropdesc-method)
	* [defineSetter(obj, prop, desc)](#defineSetter-objpropdesc-method)
	* [parseUrl(str)](#parseUrl-str-method)
	* [resolveUrl(url)](#resolveUrl-url-method)
	* [hasSameOrigin(url)](#hasSameOrigin-url-method)

<a name="methods" />
## Methods

<a name="typeOf-o-method" />
### [typeOf(o)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L12 "Defined at: src/javascript/core/utils/Basic.js:12")

Gets the true type of the built-in object (better version of typeof).

__Arguments__
* **o** `Object`  
Object to check.

<a name="extend-targetobj-method" />
### [extend(target, [obj])](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L37 "Defined at: src/javascript/core/utils/Basic.js:37")

Extends the specified object with another object.

__Arguments__
* **target** `Object`  
Object to extend.
* **[obj]** `Object`  
Multiple objects to extend with.

<a name="each-objcallback-method" />
### [each(obj, callback)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L65 "Defined at: src/javascript/core/utils/Basic.js:65")

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__
* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="isEmptyObj-o-method" />
### [isEmptyObj(o)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L104 "Defined at: src/javascript/core/utils/Basic.js:104")

Checks if object is empty.

__Arguments__
* **o** `Object`  
Object to check.

<a name="inSeries-queuecb-method" />
### [inSeries(queue, cb)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L126 "Defined at: src/javascript/core/utils/Basic.js:126")

Recieve an array of functions (usually async) to call in sequence, each  function
receives a callback as first argument that it should call, when it completes. Finally,
after everything is complete, main callback is called. Passing truthy value to the
callback as a first argument will interrupt the sequence and invoke main callback
immediately.

__Arguments__
* **queue** `Array`  
Array of functions to call in sequence
* **cb** `Function`  
Main callback that is called in the end, or in case of erro

<a name="inArray-needlearray-method" />
### [inArray(needle, array)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L161 "Defined at: src/javascript/core/utils/Basic.js:161")

Find an element in array and return it's index if present, otherwise return -1.

__Arguments__
* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="toArray-obj-method" />
### [toArray(obj)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L215 "Defined at: src/javascript/core/utils/Basic.js:215")

Forces anything into an array.

__Arguments__
* **obj** `Object`  
Object with length field.

<a name="guid-prefix-method" />
### [guid(prefix)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L234 "Defined at: src/javascript/core/utils/Basic.js:234")

Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact milisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an ansteriod. Y

__Arguments__
* **prefix** `String`  
to prepend (by default 'o' will be prepended).

<a name="trim-str-method" />
### [trim(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L261 "Defined at: src/javascript/core/utils/Basic.js:261")

Trims white spaces around the string

__Arguments__
* **str** `String`  


<a name="parseSizeStr-size-method" />
### [parseSizeStr(size)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L277 "Defined at: src/javascript/core/utils/Basic.js:277")

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__
* **size** `String/Number`  
String to parse or number to just pass through.

<a name="get-id-method" />
### [get(id)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L13 "Defined at: src/javascript/core/utils/Dom.js:13")

Get DOM Element by it's id.

__Arguments__
* **id** `String`  
Identifier of the DOM Element

<a name="hasClass-objname-method" />
### [hasClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L29 "Defined at: src/javascript/core/utils/Dom.js:29")

Checks if specified DOM element has specified class.

__Arguments__
* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-objname-method" />
### [addClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L49 "Defined at: src/javascript/core/utils/Dom.js:49")

Adds specified className to specified DOM element.

__Arguments__
* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-objname-method" />
### [removeClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L63 "Defined at: src/javascript/core/utils/Dom.js:63")

Removes specified className from specified DOM element.

__Arguments__
* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-objname-method" />
### [getStyle(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L79 "Defined at: src/javascript/core/utils/Dom.js:79")

Returns a given computed style of a DOM element.

__Arguments__
* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="getPos-noderoot-method" />
### [getPos(node, root)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L96 "Defined at: src/javascript/core/utils/Dom.js:96")

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__
* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-node-method" />
### [getSize(node)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L159 "Defined at: src/javascript/core/utils/Dom.js:159")

Returns the size of the specified node in pixels.

__Arguments__
* **node** `Node`  
Node to get the size of.

<a name="utf8_encode-str-method" />
### [utf8_encode(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L13 "Defined at: src/javascript/core/utils/Encode.js:13")

Encode string with UTF-8

__Arguments__
* **str** `String`  
String to encode

<a name="utf8_decode-str-method" />
### [utf8_decode(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L26 "Defined at: src/javascript/core/utils/Encode.js:26")

Decode UTF-8 encoded string

__Arguments__
* **str** `String`  
String to decode

<a name="atob-data-method" />
### [atob(data)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L38 "Defined at: src/javascript/core/utils/Encode.js:38")

Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js

__Arguments__
* **data** `String`  
String to decode

<a name="btoa-data-method" />
### [btoa(data)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L107 "Defined at: src/javascript/core/utils/Encode.js:107")

Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js

__Arguments__
* **data** `String`  
String to encode

<a name="addEvent-objnamecallbackoptional-method" />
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

<a name="removeEvent-objnameoptional-method" />
### [removeEvent(obj, name, (optional))](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L90 "Defined at: src/javascript/core/utils/Events.js:90")

Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

__Arguments__
* **obj** `Object`  
DOM element to remove event listener(s) from.
* **name** `String`  
Name of event listener to remove.
* **(optional)** `Function|String`  
might be a callback or unique key to match.

<a name="removeAllEvents-objoptional-method" />
### [removeAllEvents(obj, (optional))](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L160 "Defined at: src/javascript/core/utils/Events.js:160")

Remove all kind of events from the specified object

__Arguments__
* **obj** `Object`  
DOM element to remove event listeners from.
* **(optional)** `String`  
unique key to match, when removing events.

<a name="defineProperty-objpropdesc-method" />
### [defineProperty(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L15 "Defined at: src/javascript/core/utils/Extra.js:15")

Defines property with specified descriptor on an object

__Arguments__
* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="defineGetter-objpropdesc-method" />
### [defineGetter(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L37 "Defined at: src/javascript/core/utils/Extra.js:37")

Defines getter for the property

__Arguments__
* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="defineSetter-objpropdesc-method" />
### [defineSetter(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L50 "Defined at: src/javascript/core/utils/Extra.js:50")

Defines setter for the property

__Arguments__
* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="parseUrl-str-method" />
### [parseUrl(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L12 "Defined at: src/javascript/core/utils/Url.js:12")

Parse url into separate components and fill in absent parts with parts from current url,
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js

__Arguments__
* **str** `String`  
Url to parse (defaults to empty string if undefined)

<a name="resolveUrl-url-method" />
### [resolveUrl(url)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L71 "Defined at: src/javascript/core/utils/Url.js:71")

Resolve url - among other things will turn relative url to absolute

__Arguments__
* **url** `String`  
Either absolute or relative

<a name="hasSameOrigin-url-method" />
### [hasSameOrigin(url)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L90 "Defined at: src/javascript/core/utils/Url.js:90")

Check if specified url has the same origin as the current document

__Arguments__
* **url** `String|Object`  



