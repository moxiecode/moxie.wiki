_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.core.utils.Dom_

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
	* [get(id)](#get-method-id)  
	* [hasClass(obj, name)](#hasClass-method-objname) `static` 
	* [addClass(obj, name)](#addClass-method-objname) `static` 
	* [removeClass(obj, name)](#removeClass-method-objname) `static` 
	* [getStyle(obj, name)](#getStyle-method-objname) `static` 
	* [getPos(node, root)](#getPos-method-noderoot) `static` 
	* [getSize(node)](#getSize-method-node) `static` 

## Methods

<a name="get-method-id" />

### [get(id)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Dom.js#L19 "Defined at: src\javascript\core\utils\Dom.js:19") 
##### 

Get DOM Element by it's id.

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="hasClass-method-objname" />

### [hasClass(obj, name)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Dom.js#L33 "Defined at: src\javascript\core\utils\Dom.js:33") `static`
##### 

Checks if specified DOM element has specified class.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-method-objname" />

### [addClass(obj, name)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Dom.js#L50 "Defined at: src\javascript\core\utils\Dom.js:50") `static`
##### 

Adds specified className to specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-method-objname" />

### [removeClass(obj, name)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Dom.js#L64 "Defined at: src\javascript\core\utils\Dom.js:64") `static`
##### 

Removes specified className from specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-method-objname" />

### [getStyle(obj, name)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Dom.js#L81 "Defined at: src\javascript\core\utils\Dom.js:81") `static`
##### 

Returns a given computed style of a DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="getPos-method-noderoot" />

### [getPos(node, root)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Dom.js#L98 "Defined at: src\javascript\core\utils\Dom.js:98") `static`
##### 

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-method-node" />

### [getSize(node)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Dom.js#L161 "Defined at: src\javascript\core\utils\Dom.js:161") `static`
##### 

Returns the size of the specified node in pixels.

__Arguments__

* **node** `Node`  
Node to get the size of.


