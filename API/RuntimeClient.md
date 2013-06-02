## Table of Contents
* [Constructor](#RuntimeClient-method)
* [Methods](#methods)
	* [connectRuntime(options)](#connectRuntime-options-method) 
	* [getRuntime()](#getRuntime--method) 
	* [disconnectRuntime()](#disconnectRuntime--method) 

<a name="methods" />
## Methods

<a name="connectRuntime-options-method" />
### [connectRuntime(options)](/moxiecode/moxie/blob/master/src/javascript/runtime/RuntimeClient.js#L25 "Defined at: src/javascript/runtime/RuntimeClient.js:25") 

Connects to the runtime specified by the options. Will either connect to existing runtime or create a new one.
Increments number of clients connected to the specified runtime.

__Arguments__
* **options** `Mixed`  
Can be a runtme uid or a set of key-value pairs defining requirements and pre-requisites

<a name="getRuntime--method" />
### [getRuntime()](/moxiecode/moxie/blob/master/src/javascript/runtime/RuntimeClient.js#L105 "Defined at: src/javascript/runtime/RuntimeClient.js:105") 

Returns the runtime to which the client is currently connected.

<a name="disconnectRuntime--method" />
### [disconnectRuntime()](/moxiecode/moxie/blob/master/src/javascript/runtime/RuntimeClient.js#L115 "Defined at: src/javascript/runtime/RuntimeClient.js:115") 

Disconnects from the runtime. Decrements number of clients connected to the specified runtime.


