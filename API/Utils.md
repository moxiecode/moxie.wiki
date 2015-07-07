_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
	* [typeOf(o)](#typeOf-method-o) `static`
	* [extend(target, [obj])](#extend-method-targetobj) `static`
	* [each(obj, callback)](#each-method-objcallback) `static`
	* [isEmptyObj(o)](#isEmptyObj-method-o) `static`
	* [inSeries(queue, cb)](#inSeries-method-queuecb) `static`
	* [inParallel(queue, cb)](#inParallel-method-queuecb) `static`
	* [inArray(needle, array)](#inArray-method-needlearray) `static`
	* [toArray(obj)](#toArray-method-obj) `static`
	* [guid(prefix)](#guid-method-prefix) `static`
	* [trim(str)](#trim-method-str) `static`
	* [parseSizeStr(size)](#parseSizeStr-method-size) `static`
	* [get(id)](#get-method-id) 
	* [hasClass(obj, name)](#hasClass-method-objname) `static`
	* [addClass(obj, name)](#addClass-method-objname) `static`
	* [removeClass(obj, name)](#removeClass-method-objname) `static`
	* [getStyle(obj, name)](#getStyle-method-objname) `static`
	* [getPos(node, root)](#getPos-method-noderoot) `static`
	* [getSize(node)](#getSize-method-node) `static`
	* [utf8_encode(str)](#utf8_encode-method-str) `static`
	* [utf8_decode(str)](#utf8_decode-method-str) `static`
	* [atob(data)](#atob-method-data) `static`
	* [btoa(data)](#btoa-method-data) `static`
	* [addEvent(obj, name, callback, [key])](#addEvent-method-objnamecallbackkey) `static`
	* [removeEvent(obj, name, [callback])](#removeEvent-method-objnamecallback) `static`
	* [removeAllEvents(obj, [key])](#removeAllEvents-method-objkey) `static`
	* [defineProperty(obj, prop, desc)](#defineProperty-method-objpropdesc) `static`
	* [defineGetter(obj, prop, desc)](#defineGetter-method-objpropdesc) `static`
	* [defineSetter(obj, prop, desc)](#defineSetter-method-objpropdesc) `static`
	* [parseUrl(url)](#parseUrl-method-url) `static`
	* [resolveUrl(url)](#resolveUrl-method-url) `static`
	* [hasSameOrigin(url)](#hasSameOrigin-method-url) 

<a name="methods" />
## Methods

<a name="typeOf-method-o" />
### [typeOf(o)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L12 "Defined at: src/javascript/core/utils/Basic.js:12") `static`

Gets the true type of the built-in object (better version of typeof).

__Arguments__

* **o** `Object`  
Object to check.

<a name="extend-method-targetobj" />
### [extend(target, [obj])](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L37 "Defined at: src/javascript/core/utils/Basic.js:37") `static`

Extends the specified object with another object.

__Arguments__

* **target** `Object`  
Object to extend.
* **[obj]** `Object`  
Multiple objects to extend with.

<a name="each-method-objcallback" />
### [each(obj, callback)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L65 "Defined at: src/javascript/core/utils/Basic.js:65") `static`

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="isEmptyObj-method-o" />
### [isEmptyObj(o)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L98 "Defined at: src/javascript/core/utils/Basic.js:98") `static`

Checks if object is empty.

__Arguments__

* **o** `Object`  
Object to check.

<a name="inSeries-method-queuecb" />
### [inSeries(queue, cb)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L120 "Defined at: src/javascript/core/utils/Basic.js:120") `static`

Recieve an array of functions (usually async) to call in sequence, each  function
receives a callback as first argument that it should call, when it completes. Finally,
after everything is complete, main callback is called. Passing truthy value to the
callback as a first argument will interrupt the sequence and invoke main callback
immediately.

__Arguments__

* **queue** `Array`  
Array of functions to call in sequence
* **cb** `Function`  
Main callback that is called in the end, or in case of error

<a name="inParallel-method-queuecb" />
### [inParallel(queue, cb)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L155 "Defined at: src/javascript/core/utils/Basic.js:155") `static`

Recieve an array of functions (usually async) to call in parallel, each  function
receives a callback as first argument that it should call, when it completes. After 
everything is complete, main callback is called. Passing truthy value to the
callback as a first argument will interrupt the process and invoke main callback
immediately.

__Arguments__

* **queue** `Array`  
Array of functions to call in sequence
* **cb** `Function`  
Main callback that is called in the end, or in case of error

<a name="inArray-method-needlearray" />
### [inArray(needle, array)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L191 "Defined at: src/javascript/core/utils/Basic.js:191") `static`

Find an element in array and return it's index if present, otherwise return -1.

__Arguments__

* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="toArray-method-obj" />
### [toArray(obj)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L265 "Defined at: src/javascript/core/utils/Basic.js:265") `static`

Forces anything into an array.

__Arguments__

* **obj** `Object`  
Object with length field.

<a name="guid-method-prefix" />
### [guid(prefix)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L284 "Defined at: src/javascript/core/utils/Basic.js:284") `static`

Generates an unique ID. The only way a user would be able to get the same ID is if the two persons
at the same exact millisecond manage to get the same 5 random numbers between 0-65535; it also uses 
a counter so each ID is guaranteed to be unique for the given page. It is more probable for the earth 
to be hit with an asteroid.

__Arguments__

* **prefix** `String`  
to prepend (by default 'o' will be prepended).

<a name="trim-method-str" />
### [trim(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L311 "Defined at: src/javascript/core/utils/Basic.js:311") `static`

Trims white spaces around the string

__Arguments__

* **str** `String`  


<a name="parseSizeStr-method-size" />
### [parseSizeStr(size)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L327 "Defined at: src/javascript/core/utils/Basic.js:327") `static`

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* **size** `String/Number`  
String to parse or number to just pass through.

<a name="get-method-id" />
### [get(id)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L13 "Defined at: src/javascript/core/utils/Dom.js:13") 

Get DOM Element by it's id.

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="hasClass-method-objname" />
### [hasClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L28 "Defined at: src/javascript/core/utils/Dom.js:28") `static`

Checks if specified DOM element has specified class.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-method-objname" />
### [addClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L45 "Defined at: src/javascript/core/utils/Dom.js:45") `static`

Adds specified className to specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-method-objname" />
### [removeClass(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L59 "Defined at: src/javascript/core/utils/Dom.js:59") `static`

Removes specified className from specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-method-objname" />
### [getStyle(obj, name)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L76 "Defined at: src/javascript/core/utils/Dom.js:76") `static`

Returns a given computed style of a DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="getPos-method-noderoot" />
### [getPos(node, root)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L93 "Defined at: src/javascript/core/utils/Dom.js:93") `static`

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-method-node" />
### [getSize(node)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Dom.js#L156 "Defined at: src/javascript/core/utils/Dom.js:156") `static`

Returns the size of the specified node in pixels.

__Arguments__

* **node** `Node`  
Node to get the size of.

<a name="utf8_encode-method-str" />
### [utf8_encode(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L13 "Defined at: src/javascript/core/utils/Encode.js:13") `static`

Encode string with UTF-8

__Arguments__

* **str** `String`  
String to encode

<a name="utf8_decode-method-str" />
### [utf8_decode(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L26 "Defined at: src/javascript/core/utils/Encode.js:26") `static`

Decode UTF-8 encoded string

__Arguments__

* **str** `String`  
String to decode

<a name="atob-method-data" />
### [atob(data)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L38 "Defined at: src/javascript/core/utils/Encode.js:38") `static`

Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js

__Arguments__

* **data** `String`  
String to decode

<a name="btoa-method-data" />
### [btoa(data)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Encode.js#L107 "Defined at: src/javascript/core/utils/Encode.js:107") `static`

Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js

__Arguments__

* **data** `String`  
String to encode

<a name="addEvent-method-objnamecallbackkey" />
### [addEvent(obj, name, callback, [key])](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L25 "Defined at: src/javascript/core/utils/Events.js:25") `static`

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
### [removeEvent(obj, name, [callback])](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L87 "Defined at: src/javascript/core/utils/Events.js:87") `static`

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
### [removeAllEvents(obj, [key])](/moxiecode/moxie/blob/master/src/javascript/core/utils/Events.js#L147 "Defined at: src/javascript/core/utils/Events.js:147") `static`

Remove all kind of events from the specified object

__Arguments__

* **obj** `Object`  
DOM element to remove event listeners from.
* **[key]** `String`  
unique key to match, when removing events.

<a name="defineProperty-method-objpropdesc" />
### [defineProperty(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L15 "Defined at: src/javascript/core/utils/Extra.js:15") `static`

Defines property with specified descriptor on an object

__Arguments__

* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="defineGetter-method-objpropdesc" />
### [defineGetter(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L37 "Defined at: src/javascript/core/utils/Extra.js:37") `static`

Defines getter for the property

__Arguments__

* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="defineSetter-method-objpropdesc" />
### [defineSetter(obj, prop, desc)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Extra.js#L50 "Defined at: src/javascript/core/utils/Extra.js:50") `static`

Defines setter for the property

__Arguments__

* **obj** `Object`  
Object to add property to
* **prop** `String`  
Property name
* **desc** `Object`  
Set of key-value pairs defining descriptor for the property

<a name="parseUrl-method-url" />
### [parseUrl(url)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L12 "Defined at: src/javascript/core/utils/Url.js:12") `static`

Parse url into separate components and fill in absent parts with parts from current url,
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js

__Arguments__

* **url** `String`  
Url to parse (defaults to empty string if undefined)

<a name="resolveUrl-method-url" />
### [resolveUrl(url)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L81 "Defined at: src/javascript/core/utils/Url.js:81") `static`

Resolve url - among other things will turn relative url to absolute

__Arguments__

* **url** `String|Object`  
Either absolute or relative, or a result of parseUrl call

<a name="hasSameOrigin-method-url" />
### [hasSameOrigin(url)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Url.js#L100 "Defined at: src/javascript/core/utils/Url.js:100") 

Check if specified url has the same origin as the current document

__Arguments__

* **url** `String|Object`  



