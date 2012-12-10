o.Image is image preloading and manipulation utility. Additionally it provides access to image meta info (Exif, GPS) and raw binary data. 

## Constructor

```javascript
var img = new o.Image();
````

## Methods

* [load](#load)
* [clone](#clone)

<a name="load" />
### load()

Loads image from various sources. Currently the source for new image can be: o.Image (another existing image), o.Blob/o.File or URL (image will be downloaded from remote destination and loaded in memory). Depending on the type of the source, arguments - differ.

#### load(img, exact)

Loads image from the specified **img** source (clones it). If **exact** argument is provided and equal to _true_, resulting image will be "exact" copy of the source, including meta info (such as Exif, GPS, IPTC, etc), otherwise - a mere visual copy.

__Arguments__

<a name="clone" />
### clone()

Simply alias