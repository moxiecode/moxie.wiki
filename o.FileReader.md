Utility for preloading o.Blob/o.File objects in memory. By design closely follows [W3C FileReader](http://www.w3.org/TR/FileAPI/#dfn-filereader) interface. Where possible uses native FileReader, where - not falls back to shims.

## Constructor

````javascript
var reader = new o.FileReader();
````

## Properties

* [readyState](#readyState)
* [result](#result)

## Methods

* [readAsBinaryString](#readAsBinaryString)
* [readAsDataURL](#readAsDataURL)
* [readAsText](#readAsText)
* [abort](#abort)

## Events
* [loadstart](#loadstart)
* [progress](#progress)
* [load](#load)
* [abort](#abort)
* [error](#error)
* [loadend](#loadend)

## Properties

<a name="readyState" />
### readyState

Contains current state of o.FileReader object. Can take values of o.FileReader.EMPTY, o.FileReader.LOADING and o.FileReader.DONE. Default is o.FileReader.EMPTY.

---------------------------------------

## Methods

<a name="readAsBinaryString" />
### readAsBinaryString()

Reads o.File/o.Blob object contents to binary string.


