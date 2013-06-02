## Table of Contents
* [Constructor](#XMLHttpRequest-method)
* [Properties](#properties)
	* [timeout](#timeout-property) 
	* [readyState](#readyState-property) 
	* [withCredentials](#withCredentials-property) 
	* [status](#status-property) 
	* [statusText](#statusText-property) 
	* [responseType](#responseType-property) 
	* [responseXML](#responseXML-property) 
	* [responseText](#responseText-property) 
	* [response](#response-property) 
	* [uid](#uid-property) 
	* [upload](#upload-property) 
* [Methods](#methods)
	* [open(method, url, [async=true], [user], [password])](#open-methodurlasynctrueuserpassword-method) 
	* [setRequestHeader(header, value)](#setRequestHeader-headervalue-method) 
	* [getAllResponseHeaders()](#getAllResponseHeaders--method) 
	* [getResponseHeader(header)](#getResponseHeader-header-method) 
	* [overrideMimeType()](#overrideMimeType--method) 
	* [send([data], [options])](#send-dataoptions-method) 
	* [abort()](#abort--method) 

## Constructor
<a name="XMLHttpRequest--method" />
### [XMLHttpRequest()](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L91 "Defined at: src/javascript/xhr/XMLHttpRequest.js:91") 

Implementation of XMLHttpRequest

<a name="properties" />
## Properties

<a name="timeout-property" />
### [timeout](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L107 "Defined at: src/javascript/xhr/XMLHttpRequest.js:107") 

The amount of milliseconds a request can take before being terminated. Initially zero. Zero means there is no timeout.

<a name="readyState-property" />
### [readyState](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L116 "Defined at: src/javascript/xhr/XMLHttpRequest.js:116") 

Current state, can take following values:
UNSENT (numeric value 0)
The object has been constructed.

OPENED (numeric value 1)
The open() method has been successfully invoked. During this state request headers can be set using setRequestHeader() and the request can be made using the send() method.

HEADERS_RECEIVED (numeric value 2)
All redirects (if any) have been followed and all HTTP headers of the final response have been received. Several response members of the object are now available.

LOADING (numeric value 3)
The response entity body is being received.

DONE (numeric value 4)

<a name="withCredentials-property" />
### [withCredentials](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L138 "Defined at: src/javascript/xhr/XMLHttpRequest.js:138") 

True when user credentials are to be included in a cross-origin request. False when they are to be excluded
in a cross-origin request and when cookies are to be ignored in its response. Initially false.

<a name="status-property" />
### [status](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L148 "Defined at: src/javascript/xhr/XMLHttpRequest.js:148") 

Returns the HTTP status code.

<a name="statusText-property" />
### [statusText](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L157 "Defined at: src/javascript/xhr/XMLHttpRequest.js:157") 

Returns the HTTP status text.

<a name="responseType-property" />
### [responseType](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L165 "Defined at: src/javascript/xhr/XMLHttpRequest.js:165") 

Returns the response type. Can be set to change the response type. Values are:
the empty string (default), "arraybuffer", "blob", "document", "json", and "text".

<a name="responseXML-property" />
### [responseXML](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L174 "Defined at: src/javascript/xhr/XMLHttpRequest.js:174") 

Returns the document response entity body.

Throws an "InvalidStateError" exception if responseType is not the empty string or "document".

<a name="responseText-property" />
### [responseText](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L184 "Defined at: src/javascript/xhr/XMLHttpRequest.js:184") 

Returns the text response entity body.

Throws an "InvalidStateError" exception if responseType is not the empty string or "text".

<a name="response-property" />
### [response](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L194 "Defined at: src/javascript/xhr/XMLHttpRequest.js:194") 

Returns the response entity body (http://www.w3.org/TR/XMLHttpRequest/#response-entity-body).
Can become: ArrayBuffer, Blob, Document, JSON, Text

<a name="uid-property" />
### [uid](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L237 "Defined at: src/javascript/xhr/XMLHttpRequest.js:237") 

Unique id of the component

<a name="upload-property" />
### [upload](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L245 "Defined at: src/javascript/xhr/XMLHttpRequest.js:245") 

Target for Upload events


<a name="methods" />
## Methods

<a name="open-methodurlasynctrueuserpassword-method" />
### [open(method, url, [async=true], [user], [password])](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L254 "Defined at: src/javascript/xhr/XMLHttpRequest.js:254") 

Sets the request method, request URL, synchronous flag, request username, and request password.

Throws a "SyntaxError" exception if one of the following is true:

method is not a valid HTTP method.
url cannot be resolved.
url contains the "user:password" format in the userinfo production.
Throws a "SecurityError" exception if method is a case-insensitive match for CONNECT, TRACE or TRACK.

Throws an "InvalidAccessError" exception if one of the following is true:

Either user or password is passed as argument and the origin of url does not match the XMLHttpRequest origin.
There is an associated XMLHttpRequest document and either the timeout attribute is not zero,
the withCredentials attribute is true, or the responseType attribute is not the empty string.

__Arguments__
* **method** `String`  
HTTP method to use on request
* **url** `String`  
URL to request
* **[async=true]** `Boolean`  
If false request will be done in synchronous manner. Asynchronous by default.
* **[user]** `String`  
Username to use in HTTP authentication process on server-side
* **[password]** `String`  
Password to use in HTTP authentication process on server-side

<a name="setRequestHeader-headervalue-method" />
### [setRequestHeader(header, value)](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L346 "Defined at: src/javascript/xhr/XMLHttpRequest.js:346") 

Appends an header to the list of author request headers, or if header is already
in the list of author request headers, combines its value with value.

Throws an "InvalidStateError" exception if the state is not OPENED or if the send() flag is set.
Throws a "SyntaxError" exception if header is not a valid HTTP header field name or if value
is not a valid HTTP header field value.

__Arguments__
* **header** `String`  

* **value** `String|Number`  


<a name="getAllResponseHeaders--method" />
### [getAllResponseHeaders()](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L419 "Defined at: src/javascript/xhr/XMLHttpRequest.js:419") 

Returns all headers from the response, with the exception of those whose field name is Set-Cookie or Set-Cookie2.

<a name="getResponseHeader-header-method" />
### [getResponseHeader(header)](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L429 "Defined at: src/javascript/xhr/XMLHttpRequest.js:429") 

Returns the header field value from the response of which the field name matches header, 
unless the field name is Set-Cookie or Set-Cookie2.

__Arguments__
* **header** `String`  


<a name="overrideMimeType--method" />
### [overrideMimeType()](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L466 "Defined at: src/javascript/xhr/XMLHttpRequest.js:466") 

Sets the Content-Type header for the response to mime.
Throws an "InvalidStateError" exception if the state is LOADING or DONE.
Throws a "SyntaxError" exception if mime is not a valid media type.

__Arguments__

<a name="send-dataoptions-method" />
### [send([data], [options])](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L501 "Defined at: src/javascript/xhr/XMLHttpRequest.js:501") 

Initiates the request. The optional argument provides the request entity body.
The argument is ignored if request method is GET or HEAD.

Throws an "InvalidStateError" exception if the state is not OPENED or if the send() flag is set.

__Arguments__
* **[data]** `Blob|Document|String|FormData`  
Request entity body
* **[options]** `Object`  
Set of requirements and pre-requisities for runtime initialization

<a name="abort--method" />
### [abort()](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L583 "Defined at: src/javascript/xhr/XMLHttpRequest.js:583") 

Cancels any network activity.


