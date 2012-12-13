# Utils
_Defined at: [src/javascript/core/Utils.js:14](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L14)_ 


Not a real class, just a way to group generic static functions, all functions are meant to be invoked in mOxie namespace,
e.g. mOxie.extend() or o.extend()

## Methods

* [extend](#extend)
* [each](#each)
* [typeOf](#typeOf)
* [isEmptyObj](#isEmptyObj)
* [inSeries](#inSeries)
* [inArray](#inArray)
* [toArray](#toArray)
* [xmlEncode](#xmlEncode)
* [inherit](#inherit)
* [guid](#guid)
* [trim](#trim)
* [hasClass](#hasClass)
* [addClass](#addClass)
* [removeClass](#removeClass)
* [getStyle](#getStyle)
* [getPos](#getPos)
* [getSize](#getSize)
* [parseSizeStr](#parseSizeStr)
* [addEvent](#addEvent)
* [removeEvent](#removeEvent)
* [removeAllEvents](#removeAllEvents)
* [defineProperty](#defineProperty)
* [defineGetter](#defineGetter)
* [defineSetter](#defineSetter)
* [parseUrl](#parseUrl)
* [resolveUrl](#resolveUrl)
* [utf8_encode](#utf8_encode)
* [utf8_decode](#utf8_decode)
* [atob](#atob)
* [btoa](#btoa)

## Methods


__Arguments__

<a name="extend" />
### extend(target, [obj])
_Defined at: [src/javascript/core/Utils.js:23](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L23)_


Extends the specified object with another object.
* **target** _(Object)_ Object to extend.
* **[obj]** _(Object)_ Multiple objects to extend with.

---------------------------------------


__Arguments__

<a name="each" />
### each(obj, callback)
_Defined at: [src/javascript/core/Utils.js:50](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L50)_


Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.
* **obj** _(Object)_ Object to iterate.
* **callback** _(Function)_ Callback function to execute for each item.

---------------------------------------


__Arguments__

<a name="typeOf" />
### typeOf(o)
_Defined at: [src/javascript/core/Utils.js:92](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L92)_


Gets the true type of the built-in object (better version of typeof).
* **o** _(Object)_ Object to check.

---------------------------------------


__Arguments__

<a name="isEmptyObj" />
### isEmptyObj(o)
_Defined at: [src/javascript/core/Utils.js:113](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L113)_


Checks if object is empty.
* **o** _(Object)_ Object to check.

---------------------------------------


__Arguments__

<a name="inSeries" />
### inSeries(queue, cb)
_Defined at: [src/javascript/core/Utils.js:133](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L133)_


Recieve an array of functions (usually async) to call in sequence, each  function
receives a callback as first argument that it should call, when it completes. Finally,
after everything is complete, main callback is called. Passing truthy value to the 
callback as a first argument will interrupt the sequence and invoke main callback 
immediately.
* **queue** _(Array)_ Array of functions to call in sequence
* **cb** _(Function)_ Main callback that is called in the end, or in case of error

---------------------------------------


__Arguments__

<a name="inArray" />
### inArray(needle, array)
_Defined at: [src/javascript/core/Utils.js:163](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L163)_


Find an element in array and return it's index if present, otherwise return -1.
* **needle** _(Mixed)_ Element to find
* **array** _(Array)_ 

---------------------------------------


__Arguments__

<a name="toArray" />
### toArray(obj)
_Defined at: [src/javascript/core/Utils.js:187](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L187)_


Forces anything into an array.
* **obj** _(Object)_ Object with length field.

---------------------------------------


__Arguments__

<a name="xmlEncode" />
### xmlEncode(s)
_Defined at: [src/javascript/core/Utils.js:205](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L205)_


Encodes the specified string.
* **s** _(String)_ String to encode.

---------------------------------------


__Arguments__

<a name="inherit" />
### inherit(proto, ext)
_Defined at: [src/javascript/core/Utils.js:221](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L221)_


Inherit one object from another object or from constructor. 
Optionally call init method on final object (if defined) and pass remaining arguments to it.
* **proto** _(Object/Function)_ 
* **ext** _(Object/Function)_ 

---------------------------------------


__Arguments__

<a name="guid" />
### guid(prefix)
_Defined at: [src/javascript/core/Utils.js:256](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L256)_


Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact milisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an ansteriod. Y
* **prefix** _(String)_ to prepend (by default 'o' will be prepended).

---------------------------------------


__Arguments__

<a name="trim" />
### trim(str)
_Defined at: [src/javascript/core/Utils.js:283](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L283)_


Trims white spaces around the string
* **str** _(String)_ 

---------------------------------------


__Arguments__

<a name="hasClass" />
### hasClass(obj, name)
_Defined at: [src/javascript/core/Utils.js:300](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L300)_


Checks if specified DOM element has specified class.
* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Class name

---------------------------------------


__Arguments__

<a name="addClass" />
### addClass(obj, name)
_Defined at: [src/javascript/core/Utils.js:320](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L320)_


Adds specified className to specified DOM element.
* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Class name

---------------------------------------


__Arguments__

<a name="removeClass" />
### removeClass(obj, name)
_Defined at: [src/javascript/core/Utils.js:334](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L334)_


Removes specified className from specified DOM element.
* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Class name

---------------------------------------


__Arguments__

<a name="getStyle" />
### getStyle(obj, name)
_Defined at: [src/javascript/core/Utils.js:350](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L350)_


Returns a given computed style of a DOM element.
* **obj** _(Object)_ DOM element like object.
* **name** _(String)_ Style you want to get from the DOM element

---------------------------------------


__Arguments__

<a name="getPos" />
### getPos(node, root)
_Defined at: [src/javascript/core/Utils.js:367](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L367)_


Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.
* **node** _(Element)_ HTML element or element id to get x, y position from.
* **root** _(Element)_ Optional root element to stop calculations at.

---------------------------------------


__Arguments__

<a name="getSize" />
### getSize(node)
_Defined at: [src/javascript/core/Utils.js:430](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L430)_


Returns the size of the specified node in pixels.
* **node** _(Node)_ Node to get the size of.

---------------------------------------


__Arguments__

<a name="parseSizeStr" />
### parseSizeStr(size)
_Defined at: [src/javascript/core/Utils.js:445](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L445)_


Parses the specified size string into a byte value. For example 10kb becomes 10240.
* **size** _(String/Number)_ String to parse or number to just pass through.

---------------------------------------


__Arguments__

<a name="addEvent" />
### addEvent(obj, name, callback, (optional))
_Defined at: [src/javascript/core/Utils.js:492](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L492)_


Adds an event handler to the specified object and store reference to the handler
in objects internal Plupload registry (@see removeEvent).
* **obj** _(Object)_ DOM element like object to add handler to.
* **name** _(String)_ Name to add event listener to.
* **callback** _(Function)_ Function to call when event occurs.
* **(optional)** _(String)_ key that might be used to add specifity to the event record.

---------------------------------------


__Arguments__

<a name="removeEvent" />
### removeEvent(obj, name, (optional))
_Defined at: [src/javascript/core/Utils.js:561](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L561)_


Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.
* **obj** _(Object)_ DOM element to remove event listener(s) from.
* **name** _(String)_ Name of event listener to remove.
* **(optional)** _(Function/String)_ might be a callback or unique key to match.

---------------------------------------


__Arguments__

<a name="removeAllEvents" />
### removeAllEvents(obj, (optional))
_Defined at: [src/javascript/core/Utils.js:631](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L631)_


Remove all kind of events from the specified object
* **obj** _(Object)_ DOM element to remove event listeners from.
* **(optional)** _(String)_ unique key to match, when removing events.

---------------------------------------


__Arguments__

<a name="defineProperty" />
### defineProperty(obj, prop, desc)
_Defined at: [src/javascript/core/Utils.js:658](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L658)_


Defines property with specified descriptor on an object
* **obj** _(Object)_ Object to add property to
* **prop** _(String)_ Property name
* **desc** _(Object)_ Set of key-value pairs defining descriptor for the property

---------------------------------------


__Arguments__

<a name="defineGetter" />
### defineGetter(obj, prop, desc)
_Defined at: [src/javascript/core/Utils.js:679](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L679)_


Defines getter for the property
* **obj** _(Object)_ Object to add property to
* **prop** _(String)_ Property name
* **desc** _(Object)_ Set of key-value pairs defining descriptor for the property

---------------------------------------


__Arguments__

<a name="defineSetter" />
### defineSetter(obj, prop, desc)
_Defined at: [src/javascript/core/Utils.js:693](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L693)_


Defines setter for the property
* **obj** _(Object)_ Object to add property to
* **prop** _(String)_ Property name
* **desc** _(Object)_ Set of key-value pairs defining descriptor for the property

---------------------------------------


__Arguments__

<a name="parseUrl" />
### parseUrl(str)
_Defined at: [src/javascript/core/Utils.js:760](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L760)_


Parse url into separate components and fill in absent parts with parts from current url,  
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js
* **str** _(String)_ Url to parse (defaults to empty string if undefined)

---------------------------------------


__Arguments__

<a name="resolveUrl" />
### resolveUrl(url)
_Defined at: [src/javascript/core/Utils.js:819](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L819)_


Resolve url - among other things will turn relative url to absolute
* **url** _(String)_ Either absolute or relative

---------------------------------------


__Arguments__

<a name="utf8_encode" />
### utf8_encode(str)
_Defined at: [src/javascript/core/Utils.js:838](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L838)_


Encode string with UTF-8
* **str** _(String)_ String to encode

---------------------------------------


__Arguments__

<a name="utf8_decode" />
### utf8_decode(str)
_Defined at: [src/javascript/core/Utils.js:850](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L850)_


Decode UTF-8 encoded string
* **str** _(String)_ String to decode

---------------------------------------


__Arguments__

<a name="atob" />
### atob(data)
_Defined at: [src/javascript/core/Utils.js:862](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L862)_


Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js
* **data** _(String)_ String to decode

---------------------------------------


__Arguments__

<a name="btoa" />
### btoa(data)
_Defined at: [src/javascript/core/Utils.js:931](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L931)_


Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js
* **data** _(String)_ String to encode

---------------------------------------


