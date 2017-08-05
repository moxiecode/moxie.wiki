_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.core.utils.Url_

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
	* [parseUrl(url)](#parseUrl-method-url) `static` 
	* [resolveUrl(url)](#resolveUrl-method-url) `static` 
	* [hasSameOrigin(url)](#hasSameOrigin-method-url)  

## Methods

<a name="parseUrl-method-url" />

### [parseUrl(url)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Url.js#L20 "Defined at: src\javascript\core\utils\Url.js:20") `static`
##### 

Parse url into separate components and fill in absent parts with parts from current url,
based on https://raw.github.com/kvz/phpjs/master/functions/url/parse_url.js

__Arguments__

* **url** `String`  
Url to parse (defaults to empty string if undefined)

<a name="resolveUrl-method-url" />

### [resolveUrl(url)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Url.js#L100 "Defined at: src\javascript\core\utils\Url.js:100") `static`
##### 

Resolve url - among other things will turn relative url to absolute

__Arguments__

* **url** `String|Object`  
Either absolute or relative, or a result of parseUrl call

<a name="hasSameOrigin-method-url" />

### [hasSameOrigin(url)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Url.js#L119 "Defined at: src\javascript\core\utils\Url.js:119") 
##### 

Check if specified url has the same origin as the current document

__Arguments__

* **url** `String|Object`  



