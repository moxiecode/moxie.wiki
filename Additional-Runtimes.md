We've added two additional runtimes in [1.2.0](https://github.com/moxiecode/moxie/releases/tag/v1.2.0) - GoogleDrive and Dropbox. They are fully functional, but not immediately available like other ones (HTML5, Flash, etc). You will need to compile them in manually. For building instructions check broad readme on [moxie](https://github.com/moxiecode/moxie) page.

<a name="runtime-googledrive" />
### GoogleDrive

As the name suggests it has something to do with Google and its [Drive](https://drive.google.com). The point is to let the users pick the files from their Google Drive and let you to manipulate them in some way - inspect the source, for example, or upload them to another server. Component instantiation logic stays the same, the only exception is that you need to supply API credentials (Client ID and API Key) in the config.

For example this is how you create _FileInput_ instance:

```javascript
var fi = new o.FileInput({
	runtime_order: 'googledrive',
	browse_button: 'browse_button',
	googledrive: {
		clientId: "CLIENT_ID_FOR_WEB_APPLICATION",
		apiKey: "API_KEY"
	}
});
```

Notice that option in the config where you provide the credentials has the same name as the runtime - this is how you pass in the parameters.

Click [here](https://console.developers.google.com/start/api?id=picker&credential=client_key) to create the project in Google Developer Console and obtain the credentials to supply.

<a name="runtime-dropbox" />
### Dropbox

On big part, everything that was said for the [GoogleDrive](#runtime-googledrive) runtime is true for the Dropbox runtime as well. Here's how _FileInput_ example will look like in this case:

```javascript
var fi = new o.FileInput({
	runtime_order: 'dropbox',
	browse_button: 'browse_button',
	dropbox: {
		appKey: "APP_KEY"
	}
});
```

Notice that the option bears the name of the runtime and sub-option name is `appKey`.

You need to create the Drop-in Application in the Dropbox [App Console](https://www.dropbox.com/developers/apps/create?app_type_checked=dropins) to obtain the key.