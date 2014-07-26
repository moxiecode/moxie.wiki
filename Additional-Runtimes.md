We've added two additional runtimes in [1.2.0](https://github.com/moxiecode/moxie/releases/tag/v1.2.0) - GoogleDrive and Dropbox. They are fully functional, but not immediately available like other ones (HTML5, Flash, etc). You will need to compile them in manually. For building instructions check broad readme on [moxie](https://github.com/moxiecode/moxie) page.

### GoogleDrive

Obviously it has something to do with Google and the [Drive](https://drive.google.com) that it provides. The point is to let users pick the files from their Google Drive and manipulate them in some way, inspect the source for example or upload them to another server. Component instantiation logic stays the same, the only exception is that you need to supply your API credentials (Client ID and API Key) in the config.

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

Notice that sub-option in the config where you provide the credentials has the same name as the runtime - this is how you pass in the parameters.

Follow this step-by-step [wizard](https://console.developers.google.com/start/api?id=picker&credential=client_key) to create the project in Google Developer Console and obtain the credentials to supply.