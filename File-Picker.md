Where possible we follow _W3C_ specs (as close as possible), but there's no spec for file picker element, so we came up with our own. Our file picker is not simply a part of upload procedure. It is more or less standalone and can also be used in conjunction with [FileReader](https://github.com/moxiecode/moxie/wiki/FileReader) component for example, in order to get hold of raw file data, even when the browser doesn't support it natively.

## Table of Contents
* [Example](#example)
* [Options](#options)
  * [browse_button](#browse_button)
  * [container](#container)
  * [accept](#accept)
  * [runtime_order](#runtime_order)
* [Properties](#properties)
  * [files](#files-property)
* [Methods](#methods)
  * [init()](#init-method)
  * [disable([state=true])](#disable-method)
  * [refresh()](#refresh-method)
* [Events](#events)
  * [ready](#ready-event)
  * [change](#change-event)
  * [mouseenter, mouseleave, mousedown and mouseup](#mouse-events)
  * [refresh](#refresh-event)


## Example

```html
	<div id="container">
		<a id="file-picker" href="javascript:;">Browse...</a>
	</div>

	<script>
		var fileInput = new moxie.file.FileInput({
			browse_button: 'file-picker', // or document.getElementById('file-picker')
			accept: [
				{title: "Images", extensions: "jpg,gif,png"} // accept only images
			]
		});

		fileInput.onchange = function(e) {
			// do something to files array
			console.info(e.target.files); // or this.files or fileInput.files
		};

		fileInput.init(); // initialize
	</script>
```

<a name="options" />

## Options

<a name="browse_button" />

### browse_button

Single required option for the _FileInput_ to be created properly (all other options are optional). Specifies the element on the page that should become a file picker. Component can even be instantiated like this:

```javascript
var fileInput = new moxie.file.FileInput('file-picker');
```

<a name="container" />

### container

By default _FileInput_ will append it's own HTML structures to the immediate parent of the [browse_button](#browse_button) element. In some cases this is not a desired behavior, for example when `browse_button` resides in dialog, that is constantly hidden and shown, or even better - destroyed and created from scratch for every popup. Third party shims, like Flash and Silverlight can hardly survive such activity. In this case you would rather want to append _File Picker_ structures to an element that resides much higher in DOM hierarchy, or even directly to the `document.body` itself. You can pass specific container element to use as a value for `container` option. _Component accepts both: ids or DOM elements_.

One drawback to using some other element as a container for _File Picker_ structures is that you are not guaranteed anymore that they will follow the `browse_button` as it gets resized or repositioned on the page, and therefore effectively keep their role as a file picker. For this reason we have a special method - [refresh()](#refresh-method). You can use it whenever you need to manually update shim's position and size to match that of `browse_button`.

<a name="accept" />

### accept

File picker can be configured to accept only files of specific format - only images, or only archive files. However there is a slight stumble point - different runtimes denote file formats differently. _HTML5/HTML4_ use MIME types, while _Flash/Silverlight_ rely on extensions. `accept` option can take in both, and convert them into each other internally.

It can be array of key-value pairs:

```javascript
	...
	accept: [
		{ title: "Images", extensions: "jpg,gif,png" },
		{ title: "Archives", extensions: "zip" }
	]
	...
```

Or a comma-delimited string of MIME types:

```javascript
	...
	accept: "image/*,application/zip"
	...
```

Check [this entry](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions#wiki-cannot-select-file-format) from Plupload _FAQ_ as well.

<a name="runtime_order" />

### runtime_order

This setting is optional. If not specified _FileInput_ (just as any other moxie component) will use default order: `html5,flash,silverlight,html4` - `html5` will be tried first and then - `flash`, etc, until functional runtime is found. Setting is useful if you want to alter the order or omit some runtimes completely.

<a name="properties" />

## Properties

<a name="files-property" />

### files

Array of file objects that were selected from the dialog. Is repopulated after each selection. Initially is set to _null_.

<a name="methods" />

## Methods

<a name="init-method" />

### init()

Necessity of a dedicated initialization method might be arguable, but there's no other way to subscribe to the events like [ready](#ready-event), which is absolutely required, since initialization might take some time depending on the runtime and environment. Call `init()` method when you have all event listeners attached and ready.

<a name="disable-method" />

### disable([state=true])

Sometimes you might want to disable file picker. While visually it might be as simple as assigning some class to `browse_button` element, you need to actually call this method with _true_ as only argument to make it not clickable. Call it with `state` set to _false_ to make it clickable again.

<a name="refresh-method" />

### refresh()

Resizes and repositions file picker shim to match the size and position of the `browse_button` element (also see [container](#container)).

<a name="events" />

## Events

<a name="ready-event" />

### ready

Initialization of the file picker might take some time, especially for non native runtimes (like `Flash` and `Silverlight`). It is asynchronous operation. Obviously it might be undesirable to have a picker element that looks like functional one, before it truly is. You can use event `ready` to catch the moment when picker becomes truly available and style your picker element accordingly.

```html
<div id="container">
	<a id="file-picker" class="disabled" href="javascript:;">Browse...</a>
</div>

<script>
	...
	fileInput.onready = function() {
	    moxie.utils.Dom.removeClass(document.getElementById('file-picker'), 'disabled');
	};
	...
</script>
```

<a name="change-event" />

### change

`change` event is triggered every time user closes the file dialog with one or several files being selected. It can be used to grab the handlers of those files. See an entry for [files](#files-property) property and also check [an example above](#example).

<a name="mouse-events" />

### mouseenter, mouseleave, mousedown and mouseup

Any DOM element can be turned into file picker. We do not automatically style file picker element in any way. You are free to provide your own stylings for the picker element and we will attach file dialog to it. After initialization your original picker element might stay or not stay accessible, depending on the runtime. This might successfully block any `:hover` or `:active` interactivity on top of it. This is why we provide `mouseenter`, `mouseleave`, `mousedown` and `mouseup` events on **FileInput** component.

```javascript
...
fileInput.onmouseenter = function() {
    moxie.utils.Dom.addClass(document.getElementById('file-picker'), 'hover');
};

fileInput.onmouseleave = function() {
    moxie.utils.Dom.removeClass(document.getElementById('file-picker'), 'hover');
};

fileInput.onmousedown = function() {
    moxie.utils.Dom.addClass(document.getElementById('file-picker'), 'active');
};

fileInput.onmouseup = function() {
    moxie.utils.Dom.removeClass(document.getElementById('file-picker'), 'active');
};
...
```

<a name="refresh-event" />

### refresh

Is triggered right after [ready](#ready-event) event, and whenever [refresh()](#refresh-method) is invoked. Check [corresponding documentation entry](#refresh-method) for more info.