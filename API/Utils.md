## Properties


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
* [defineGSetter](#defineGSetter)
* [parseUrl](#parseUrl)
* [resolveUrl](#resolveUrl)
* [utf8_encode](#utf8_encode)
* [utf8_decode](#utf8_decode)
* [atob](#atob)
* [btoa](#btoa)

## Events


## Properties


## Methods

<a name="extend" />
### extend

Extends the specified object with another object.

---------------------------------------

<a name="each" />
### each

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

---------------------------------------

<a name="typeOf" />
### typeOf

Gets the true type of the built-in object (better version of typeof).

---------------------------------------

<a name="isEmptyObj" />
### isEmptyObj

Checks if object is empty.

---------------------------------------

<a name="inSeries" />
### inSeries

Recieve an array of functions (usually async) to call in sequence, each  function
receives a callback as first argument that it should call, when it completes. Finally,
after everything is complete, main callback is called. Passing truthy value to the 
callback as a first argument will interrupt the sequence and invoke main callback 
immediately.

---------------------------------------

<a name="inArray" />
### inArray

Find an element in array and return it's index if present, otherwise return -1.

---------------------------------------

<a name="toArray" />
### toArray

Forces anything into an array.

---------------------------------------

<a name="xmlEncode" />
### xmlEncode

Encodes the specified string.

---------------------------------------

<a name="inherit" />
### inherit

Inherit one object from another object or from constructor. 
Optionally call init method on final object (if defined) and pass remaining arguments to it.

---------------------------------------

<a name="guid" />
### guid

Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact milisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an ansteriod. Y

---------------------------------------

<a name="trim" />
### trim

Trims white spaces around the string

---------------------------------------

<a name="hasClass" />
### hasClass

Checks if specified DOM element has specified class.

---------------------------------------

<a name="addClass" />
### addClass

Adds specified className to specified DOM element.

---------------------------------------

<a name="removeClass" />
### removeClass

Removes specified className from specified DOM element.

---------------------------------------

<a name="getStyle" />
### getStyle

Returns a given computed style of a DOM element.

---------------------------------------

<a name="getPos" />
### getPos

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

---------------------------------------

<a name="getSize" />
### getSize

Returns the size of the specified node in pixels.

---------------------------------------

<a name="parseSizeStr" />
### parseSizeStr

Parses the specified size string into a byte value. For example 10kb becomes 10240.

---------------------------------------

<a name="addEvent" />
### addEvent

Adds an event handler to the specified object and store reference to the handler
in objects internal Plupload registry (@see removeEvent).

---------------------------------------

<a name="removeEvent" />
### removeEvent

Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

---------------------------------------

<a name="removeAllEvents" />
### removeAllEvents

Remove all kind of events from the specified object

---------------------------------------

<a name="defineProperty" />
### defineProperty

Defines property with specified descriptor on an object

---------------------------------------

<a name="defineGetter" />
### defineGetter

Defines getter for the property

---------------------------------------

<a name="defineSetter" />
### defineSetter

Defines setter for the property

---------------------------------------

<a name="defineGSetter" />
### defineGSetter

Defines getter or setter, depending on a type param

---------------------------------------

<a name="parseUrl" />
### parseUrl

Parse url into separate components and fill in absent parts with parts from current url,  
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js

---------------------------------------

<a name="resolveUrl" />
### resolveUrl

Resolve url - among other things will turn relative url to absolute

---------------------------------------

<a name="utf8_encode" />
### utf8_encode

Encode string with UTF-8

---------------------------------------

<a name="utf8_decode" />
### utf8_decode

Decode UTF-8 encoded string

---------------------------------------

<a name="atob" />
### atob

Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js

---------------------------------------

<a name="btoa" />
### btoa

Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js

---------------------------------------


## Events


