## Table of Contents
* [Constructor](#Utils-method)
* [Methods](#methods)
	* [typeOf(o)](#typeOf-method)
	* [extend(target, [obj])](#extend-method)
	* [each(obj, callback)](#each-method)
	* [isEmptyObj(o)](#isEmptyObj-method)
	* [inSeries(queue, cb)](#inSeries-method)
	* [inArray(needle, array)](#inArray-method)
	* [toArray(obj)](#toArray-method)
	* [guid(prefix)](#guid-method)
	* [trim(str)](#trim-method)
	* [parseSizeStr(size)](#parseSizeStr-method)

<a name="methods" />
## Methods

<a name="typeOf-method" />
### [typeOf(o)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L12 "Defined at: src/javascript/core/utils/Basic.js:12")

Gets the true type of the built-in object (better version of typeof).

__Arguments__
* **o** `Object`  
Object to check.

<a name="extend-method" />
### [extend(target, [obj])](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L37 "Defined at: src/javascript/core/utils/Basic.js:37")

Extends the specified object with another object.

__Arguments__
* **target** `Object`  
Object to extend.
* **[obj]** `Object`  
Multiple objects to extend with.

<a name="each-method" />
### [each(obj, callback)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L65 "Defined at: src/javascript/core/utils/Basic.js:65")

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__
* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="isEmptyObj-method" />
### [isEmptyObj(o)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L104 "Defined at: src/javascript/core/utils/Basic.js:104")

Checks if object is empty.

__Arguments__
* **o** `Object`  
Object to check.

<a name="inSeries-method" />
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

<a name="inArray-method" />
### [inArray(needle, array)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L161 "Defined at: src/javascript/core/utils/Basic.js:161")

Find an element in array and return it's index if present, otherwise return -1.

__Arguments__
* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="toArray-method" />
### [toArray(obj)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L215 "Defined at: src/javascript/core/utils/Basic.js:215")

Forces anything into an array.

__Arguments__
* **obj** `Object`  
Object with length field.

<a name="guid-method" />
### [guid(prefix)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L234 "Defined at: src/javascript/core/utils/Basic.js:234")

Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact milisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an ansteriod. Y

__Arguments__
* **prefix** `String`  
to prepend (by default 'o' will be prepended).

<a name="trim-method" />
### [trim(str)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L261 "Defined at: src/javascript/core/utils/Basic.js:261")

Trims white spaces around the string

__Arguments__
* **str** `String`  


<a name="parseSizeStr-method" />
### [parseSizeStr(size)](/moxiecode/moxie/blob/master/src/javascript/core/utils/Basic.js#L277 "Defined at: src/javascript/core/utils/Basic.js:277")

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__
* **size** `String/Number`  
String to parse or number to just pass through.


