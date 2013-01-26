<a name="Utils" />
### Utils
_Defined at: [undefined:undefined](/moxiecode/moxie/blob/master/undefined#Lundefined)_


undefined

---------------------------------------

## Methods

* [typeOf](#typeOf)
* [extend](#extend)
* [each](#each)
* [isEmptyObj](#isEmptyObj)
* [inSeries](#inSeries)
* [inArray](#inArray)
* [toArray](#toArray)
* [guid](#guid)
* [trim](#trim)
* [parseSizeStr](#parseSizeStr)

## Methods

<a name="typeOf" />
### typeOf(o)
_Defined at: [src/javascript/core/utils/Basic.js:16](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L16)_


Gets the true type of the built-in object (better version of typeof).

__Arguments__

* **o** _(Object)_ Object to check.

---------------------------------------

<a name="extend" />
### extend(target, [obj])
_Defined at: [src/javascript/core/utils/Basic.js:40](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L40)_


Extends the specified object with another object.

__Arguments__

* **target** _(Object)_ Object to extend.
* **[obj]** _(Object)_ Multiple objects to extend with.

---------------------------------------

<a name="each" />
### each(obj, callback)
_Defined at: [src/javascript/core/utils/Basic.js:66](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L66)_


Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* **obj** _(Object)_ Object to iterate.
* **callback** _(Function)_ Callback function to execute for each item.

---------------------------------------

<a name="isEmptyObj" />
### isEmptyObj(o)
_Defined at: [src/javascript/core/utils/Basic.js:105](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L105)_


Checks if object is empty.

__Arguments__

* **o** _(Object)_ Object to check.

---------------------------------------

<a name="inSeries" />
### inSeries(queue, cb)
_Defined at: [src/javascript/core/utils/Basic.js:125](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L125)_


Recieve an array of functions (usually async) to call in sequence, each  function
receives a callback as first argument that it should call, when it completes. Finally,
after everything is complete, main callback is called. Passing truthy value to the
callback as a first argument will interrupt the sequence and invoke main callback
immediately.

__Arguments__

* **queue** _(Array)_ Array of functions to call in sequence
* **cb** _(Function)_ Main callback that is called in the end, or in case of erro

---------------------------------------

<a name="inArray" />
### inArray(needle, array)
_Defined at: [src/javascript/core/utils/Basic.js:159](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L159)_


Find an element in array and return it's index if present, otherwise return -1.

__Arguments__

* **needle** _(Mixed)_ Element to find
* **array** _(Array)_ 

---------------------------------------

<a name="toArray" />
### toArray(obj)
_Defined at: [src/javascript/core/utils/Basic.js:183](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L183)_


Forces anything into an array.

__Arguments__

* **obj** _(Object)_ Object with length field.

---------------------------------------

<a name="guid" />
### guid(prefix)
_Defined at: [src/javascript/core/utils/Basic.js:202](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L202)_


Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact milisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an ansteriod. Y

__Arguments__

* **prefix** _(String)_ to prepend (by default 'o' will be prepended).

---------------------------------------

<a name="trim" />
### trim(str)
_Defined at: [src/javascript/core/utils/Basic.js:229](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L229)_


Trims white spaces around the string

__Arguments__

* **str** _(String)_ 

---------------------------------------

<a name="parseSizeStr" />
### parseSizeStr(size)
_Defined at: [src/javascript/core/utils/Basic.js:245](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L245)_


Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* **size** _(String/Number)_ String to parse or number to just pass through.

---------------------------------------


