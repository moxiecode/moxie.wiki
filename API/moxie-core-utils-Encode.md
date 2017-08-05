_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _moxie.core.utils.Encode_

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
	* [utf8_encode(str)](#utf8_encode-method-str) `static` 
	* [utf8_decode(str)](#utf8_decode-method-str) `static` 
	* [atob(data)](#atob-method-data) `static` 
	* [btoa(data)](#btoa-method-data) `static` 

## Methods

<a name="utf8_encode-method-str" />

### [utf8_encode(str)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Encode.js#L19 "Defined at: src\javascript\core\utils\Encode.js:19") `static`
##### 

Encode string with UTF-8

__Arguments__

* **str** `String`  
String to encode

<a name="utf8_decode-method-str" />

### [utf8_decode(str)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Encode.js#L31 "Defined at: src\javascript\core\utils\Encode.js:31") `static`
##### 

Decode UTF-8 encoded string

__Arguments__

* **str** `String`  
String to decode

<a name="atob-method-data" />

### [atob(data)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Encode.js#L43 "Defined at: src\javascript\core\utils\Encode.js:43") `static`
##### 

Decode Base64 encoded string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_decode.js

__Arguments__

* **data** `String`  
String to decode

<a name="btoa-method-data" />

### [btoa(data)](/moxiecode/moxie/blob/master/src\javascript\core\utils\Encode.js#L112 "Defined at: src\javascript\core\utils\Encode.js:112") `static`
##### 

Base64 encode string (uses browser's default method if available),
from: https://raw.github.com/kvz/phpjs/master/functions/url/base64_encode.js

__Arguments__

* **data** `String`  
String to encode


