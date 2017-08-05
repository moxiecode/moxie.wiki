_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.core.utils.Basic_

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
	* [typeOf(o)](#typeOf-method-o) `static` 
	* [extend(target, [obj])](#extend-method-targetobj) `static` 
	* [extendIf(target, [obj])](#extendIf-method-targetobj) `static` 
	* [inherit(child, parent)](#inherit-method-childparent) `static` 
	* [each(obj, callback)](#each-method-objcallback) `static` 
	* [isEmptyObj(o)](#isEmptyObj-method-o) `static` 
	* [inSeries(queue, cb)](#inSeries-method-queuecb) `static` 
	* [inParallel(queue, cb)](#inParallel-method-queuecb) `static` 
	* [inArray(needle, array)](#inArray-method-needlearray) `static` 
	* [toArray(obj)](#toArray-method-obj) `static` 
	* [guid(prefix)](#guid-method-prefix) `static` 
	* [trim(str)](#trim-method-str) `static` 
	* [parseSizeStr(size)](#parseSizeStr-method-size) `static` 

## Methods

<a name="typeOf-method-o" />

### [typeOf(o)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L18 "Defined at: src\javascript\core\utils\Basic.js:18") `static`
##### 

Gets the true type of the built-in object (better version of typeof).

__Arguments__

* **o** `Object`  
Object to check.

<a name="extend-method-targetobj" />

### [extend(target, [obj])](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L42 "Defined at: src\javascript\core\utils\Basic.js:42") `static`
##### 

Extends the specified object with another object(s).

__Arguments__

* **target** `Object`  
Object to extend.
* **[obj]** `Object`  
Multiple objects to extend with.

<a name="extendIf-method-targetobj" />

### [extendIf(target, [obj])](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L56 "Defined at: src\javascript\core\utils\Basic.js:56") `static`
##### 

Extends the specified object with another object(s), but only if the property exists in the target.

__Arguments__

* **target** `Object`  
Object to extend.
* **[obj]** `Object`  
Multiple objects to extend with.

<a name="inherit-method-childparent" />

### [inherit(child, parent)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L136 "Defined at: src\javascript\core\utils\Basic.js:136") `static`
##### 

A way to inherit one `class` from another in a consisstent way (more or less)

__Arguments__

* **child** `Function`  

* **parent** `Function`  


<a name="each-method-objcallback" />

### [each(obj, callback)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L176 "Defined at: src\javascript\core\utils\Basic.js:176") `static`
##### 

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="isEmptyObj-method-o" />

### [isEmptyObj(o)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L215 "Defined at: src\javascript\core\utils\Basic.js:215") `static`
##### 

Checks if object is empty.

__Arguments__

* **o** `Object`  
Object to check.

<a name="inSeries-method-queuecb" />

### [inSeries(queue, cb)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L237 "Defined at: src\javascript\core\utils\Basic.js:237") `static`
##### 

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

### [inParallel(queue, cb)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L272 "Defined at: src\javascript\core\utils\Basic.js:272") `static`
##### 

Recieve an array of functions (usually async) to call in parallel, each  function
receives a callback as first argument that it should call, when it completes. After
everything is complete, main callback is called. Passing truthy value to the
callback as a first argument will interrupt the process and invoke main callback
immediately.

__Arguments__

* **queue** `Array`  
Array of functions to call in sequence
* **cb** `Function`  
Main callback that is called in the end, or in case of erro

<a name="inArray-method-needlearray" />

### [inArray(needle, array)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L308 "Defined at: src\javascript\core\utils\Basic.js:308") `static`
##### 

Find an element in array and return it's index if present, otherwise return -1.

__Arguments__

* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="toArray-method-obj" />

### [toArray(obj)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L382 "Defined at: src\javascript\core\utils\Basic.js:382") `static`
##### 

Forces anything into an array.

__Arguments__

* **obj** `Object`  
Object with length field.

<a name="guid-method-prefix" />

### [guid(prefix)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L401 "Defined at: src\javascript\core\utils\Basic.js:401") `static`
##### 

Generates an unique ID. The only way a user would be able to get the same ID is if the two persons
at the same exact millisecond manage to get the same 5 random numbers between 0-65535; it also uses
a counter so each ID is guaranteed to be unique for the given page. It is more probable for the earth
to be hit with an asteroid.

__Arguments__

* **prefix** `String`  
to prepend (by default 'o' will be prepended).

<a name="trim-method-str" />

### [trim(str)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L428 "Defined at: src\javascript\core\utils\Basic.js:428") `static`
##### 

Trims white spaces around the string

__Arguments__

* **str** `String`  


<a name="parseSizeStr-method-size" />

### [parseSizeStr(size)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Basic.js#L444 "Defined at: src\javascript\core\utils\Basic.js:444") `static`
##### 

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* **size** `String/Number`  
String to parse or number to just pass through.


