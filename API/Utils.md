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
* [defineGSetter](#defineGSetter)
* [parseUrl](#parseUrl)
* [resolveUrl](#resolveUrl)
* [utf8_encode](#utf8_encode)
* [utf8_decode](#utf8_decode)
* [atob](#atob)
* [btoa](#btoa)

## Methods

<a name="extend" />
### [extend](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L23)

Extends the specified object with another object.

__Arguments__

* target _**(Object)**_ Object to extend.
* obj _**(Object)**_ Multiple objects to extend with.

---------------------------------------

<a name="each" />
### [each](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L50)

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* obj _**(Object)**_ Object to iterate.
* callback _**(Function)**_ Callback function to execute for each item.

---------------------------------------

<a name="typeOf" />
### [typeOf](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L92)

Gets the true type of the built-in object (better version of typeof).

__Arguments__

* o _**(Object)**_ Object to check.

---------------------------------------

<a name="isEmptyObj" />
### [isEmptyObj](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L113)

Checks if object is empty.

__Arguments__

* o _**(Object)**_ Object to check.

---------------------------------------

<a name="inSeries" />
### [inSeries](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L133)

Recieve an array of functions (usually async) to call in sequence, each  function
receives a callback as first argument that it should call, when it completes. Finally,
after everything is complete, main callback is called. Passing truthy value to the 
callback as a first argument will interrupt the sequence and invoke main callback 
immediately.

__Arguments__

* queue _**(Array)**_ Array of functions to call in sequence
* cb _**(Function)**_ Main callback that is called in the end, or in case of error

---------------------------------------

<a name="inArray" />
### [inArray](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L163)

Find an element in array and return it's index if present, otherwise return -1.

__Arguments__

* needle _**(Mixed)**_ Element to find
* array _**(Array)**_ 

---------------------------------------

<a name="toArray" />
### [toArray](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L187)

Forces anything into an array.

__Arguments__

* obj _**(Object)**_ Object with length field.

---------------------------------------

<a name="xmlEncode" />
### [xmlEncode](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L205)

Encodes the specified string.

__Arguments__

* s _**(String)**_ String to encode.

---------------------------------------

<a name="inherit" />
### [inherit](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L221)

Inherit one object from another object or from constructor. 
Optionally call init method on final object (if defined) and pass remaining arguments to it.

__Arguments__

* proto _**(Object/Function)**_ 
* ext _**(Object/Function)**_ 

---------------------------------------

<a name="guid" />
### [guid](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L256)

Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact milisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an ansteriod. Y

__Arguments__

* prefix _**(String)**_ to prepend (by default 'o' will be prepended).

---------------------------------------

<a name="trim" />
### [trim](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L283)

Trims white spaces around the string

__Arguments__

* str _**(String)**_ 

---------------------------------------

<a name="hasClass" />
### [hasClass](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L300)

Checks if specified DOM element has specified class.

__Arguments__

* obj _**(Object)**_ DOM element like object to add handler to.
* name _**(String)**_ Class name

---------------------------------------

<a name="addClass" />
### [addClass](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L320)

Adds specified className to specified DOM element.

__Arguments__

* obj _**(Object)**_ DOM element like object to add handler to.
* name _**(String)**_ Class name

---------------------------------------

<a name="removeClass" />
### [removeClass](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L334)

Removes specified className from specified DOM element.

__Arguments__

* obj _**(Object)**_ DOM element like object to add handler to.
* name _**(String)**_ Class name

---------------------------------------

<a name="getStyle" />
### [getStyle](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L350)

Returns a given computed style of a DOM element.

__Arguments__

* obj _**(Object)**_ DOM element like object.
* name _**(String)**_ Style you want to get from the DOM element

---------------------------------------

<a name="getPos" />
### [getPos](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L367)

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* node _**(Element)**_ HTML element or element id to get x, y position from.
* root _**(Element)**_ Optional root element to stop calculations at.

---------------------------------------

<a name="getSize" />
### [getSize](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L430)

Returns the size of the specified node in pixels.

__Arguments__

* node _**(Node)**_ Node to get the size of.

---------------------------------------

<a name="parseSizeStr" />
### [parseSizeStr](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L445)

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* size _**(String/Number)**_ String to parse or number to just pass through.

---------------------------------------

<a name="addEvent" />
### [addEvent](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L492)

Adds an event handler to the specified object and store reference to the handler
in objects internal Plupload registry (@see removeEvent).

__Arguments__

* obj _**(Object)**_ DOM element like object to add handler to.
* name _**(String)**_ Name to add event listener to.
* callback _**(Function)**_ Function to call when event occurs.
* (optional) _**(String)**_ key that might be used to add specifity to the event record.

---------------------------------------

<a name="removeEvent" />
### [removeEvent](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L561)

Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

__Arguments__

* obj _**(Object)**_ DOM element to remove event listener(s) from.
* name _**(String)**_ Name of event listener to remove.
* (optional) _**(Function/String)**_ might be a callback or unique key to match.

---------------------------------------

<a name="removeAllEvents" />
### [removeAllEvents](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L631)

Remove all kind of events from the specified object

__Arguments__

* obj _**(Object)**_ DOM element to remove event listeners from.
* (optional) _**(String)**_ unique key to match, when removing events.

---------------------------------------

<a name="defineProperty" />
### [defineProperty](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L658)

Defines property with specified descriptor on an object

__Arguments__

* obj _**(Object)**_ Object to add property to
* prop _**(String)**_ Property name
* desc _**(Object)**_ Set of key-value pairs defining descriptor for the property

---------------------------------------

<a name="defineGetter" />
### [defineGetter](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L679)

Defines getter for the property

__Arguments__

* obj _**(Object)**_ Object to add property to
* prop _**(String)**_ Property name
* desc _**(Object)**_ Set of key-value pairs defining descriptor for the property

---------------------------------------

<a name="defineSetter" />
### [defineSetter](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L693)

Defines setter for the property

__Arguments__

* obj _**(Object)**_ Object to add property to
* prop _**(String)**_ Property name
* desc _**(Object)**_ Set of key-value pairs defining descriptor for the property

---------------------------------------

<a name="defineGSetter" />
### [defineGSetter](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L707)

Defines getter or setter, depending on a type param

__Arguments__

* prop _**(String)**_ Property name
* desc _**(Object)**_ Set of key-value pairs defining descriptor for the property
* type _**(String)**_ Can take value of 'set' or 'get'

---------------------------------------

<a name="parseUrl" />
### [parseUrl](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L760)

Parse url into separate components and fill in absent parts with parts from current url,  
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js

__Arguments__

* str _**(String)**_ Url to parse (defaults to empty string if undefined)

---------------------------------------

<a name="resolveUrl" />
### [resolveUrl](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L819)

Resolve url - among other things will turn relative url to absolute

__Arguments__

* url _**(String)**_ Either absolute or relative

---------------------------------------

<a name="utf8_encode" />
### [utf8_encode](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L838)

Encode string with UTF-8

__Arguments__

* str _**(String)**_ String to encode

---------------------------------------

<a name="utf8_decode" />
### [utf8_decode](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L850)

Decode UTF-8 encoded string

__Arguments__

* str _**(String)**_ String to decode

---------------------------------------

<a name="atob" />
### [atob](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L862)

Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js

__Arguments__

* data _**(String)**_ String to decode

---------------------------------------

<a name="btoa" />
### [btoa](/moxiecode/moxie/blob/master/src/javascript/core/Utils.js#L931)

Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js

__Arguments__

* data _**(String)**_ String to encode

---------------------------------------


