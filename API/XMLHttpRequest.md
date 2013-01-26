# XMLHttpRequest
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:92](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L92)_


Implementation of XMLHttpRequest

## Properties

* [timeout](#timeout)
* [readyState](#readyState)
* [withCredentials](#withCredentials)
* [status](#status)
* [statusText](#statusText)
* [responseType](#responseType)
* [responseXML](#responseXML)
* [responseText](#responseText)
* [response](#response)
* [uid](#uid)
* [upload](#upload)

## Methods

* [open](#open)
* [setRequestHeader](#setRequestHeader)
* [overrideMimeType](#overrideMimeType)
* [send](#send)
* [abort](#abort)

## Properties

<a name="timeout" />
### timeout
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:108](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L108)_


The amount of milliseconds a request can take before being terminated. Initially zero. Zero means there is no timeout.

---------------------------------------

<a name="readyState" />
### readyState
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:117](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L117)_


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

---------------------------------------

<a name="withCredentials" />
### withCredentials
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:139](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L139)_


True when user credentials are to be included in a cross-origin request. False when they are to be excluded
in a cross-origin request and when cookies are to be ignored in its response. Initially false.

---------------------------------------

<a name="status" />
### status
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:149](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L149)_


Returns the HTTP status code.

---------------------------------------

<a name="statusText" />
### statusText
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:158](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L158)_


Returns the HTTP status text.

---------------------------------------

<a name="responseType" />
### responseType
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:166](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L166)_


Returns the response type. Can be set to change the response type. Values are:
the empty string (default), "arraybuffer", "blob", "document", "json", and "text".

---------------------------------------

<a name="responseXML" />
### responseXML
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:175](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L175)_


Returns the document response entity body.

Throws an "InvalidStateError" exception if responseType is not the empty string or "document".

---------------------------------------

<a name="responseText" />
### responseText
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:185](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L185)_


Returns the text response entity body.

Throws an "InvalidStateError" exception if responseType is not the empty string or "text".

---------------------------------------

<a name="response" />
### response
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:195](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L195)_


Returns the response entity body (http://www.w3.org/TR/XMLHttpRequest/#response-entity-body).
Can become: ArrayBuffer, Blob, Document, JSON, Text

---------------------------------------

<a name="uid" />
### uid
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:234](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L234)_


Unique id of the component

---------------------------------------

<a name="upload" />
### upload
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:242](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L242)_


Target for Upload events

---------------------------------------


## Methods

<a name="open" />
### open(method, url, [async=true], [user], [password])
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:251](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L251)_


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

* **method** _(String)_ HTTP method to use on request
* **url** _(String)_ URL to request
* **[async=true]** _(Boolean)_ If false request will be done in synchronous manner. Asynchronous by default.
* **[user]** _(String)_ Username to use in HTTP authentication process on server-side
* **[password]** _(String)_ Password to use in HTTP authentication process on server-side

---------------------------------------

<a name="setRequestHeader" />
### setRequestHeader(header, value)
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:341](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L341)_


Appends an header to the list of author request headers, or if header is already
in the list of author request headers, combines its value with value.

Throws an "InvalidStateError" exception if the state is not OPENED or if the send() flag is set.
Throws a "SyntaxError" exception if header is not a valid HTTP header field name or if value
is not a valid HTTP header field value.

__Arguments__

* **header** _(String)_ 
* **value** _(String/Number)_ 

---------------------------------------

<a name="overrideMimeType" />
### overrideMimeType()
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:414](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L414)_


Sets the Content-Type header for the response to mime.
Throws an "InvalidStateError" exception if the state is LOADING or DONE.
Throws a "SyntaxError" exception if mime is not a valid media type.

__Arguments__


---------------------------------------

<a name="send" />
### send([data], [options])
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:449](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L449)_


Initiates the request. The optional argument provides the request entity body.
The argument is ignored if request method is GET or HEAD.

Throws an "InvalidStateError" exception if the state is not OPENED or if the send() flag is set.

__Arguments__

* **[data]** _(Blob/Document/String/FormData)_ Request entity body
* **[options]** _(Object)_ Set of requirements and pre-requisities for runtime initialization

---------------------------------------

<a name="abort" />
### abort
_Defined at: [src/javascript/xhr/XMLHttpRequest.js:530](/moxiecode/moxie/blob/master/src/javascript/xhr/XMLHttpRequest.js#L530)_


Cancels any network activity.

---------------------------------------


