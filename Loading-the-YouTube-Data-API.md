Note: All the code can be found here http://jsfiddle.net/sameeri/qj6hp6b8/

To work with the YouTube Data API, you have to first have the Google Client JS library loaded in your application.

```html
<script src="https://apis.google.com/js/client.js"></script>
```

We can verify that Google API JS Client library is loaded. 'gapi' is the Object created at the global level. 

```js
console.log(gapi !== undefined);
console.log(gapi);
```

To begin interacting with any Google API, we need an API Key! Assuming you have a key, 

```js
var apiKey = 'blahMyAp1Key1sAwes0me';
```
With an API key, we can now perform requests. Yay!

Register the Api Key with the client library. The client library will use this key when making requests on your behalf.

```js
gapi.client.setApiKey(apiKey);
```

It's time to interact with the YouTube Api. The Google client JS library is meant to be used with all Google client Apis. We need to load `youtube` API. We also can specify a version of the API. To do this, we will use `gapi.client.load()`. 

```js
gapi.client.load('youtube', 'v3');
```

Note that you can only load the library correctly, if your key is valid. Otherwise, a 400 Bad Request error is thrown. 

If no error is thrown, then we can observe the `youTube` object on the `gapi.client`.

```js
console.log('Youtube API', gapi.client.youtube);
```

Wait, hold on! I see an undefined. The reason is an Asynchronous JavaScript call has been made to load the youtube api. When the call finishes. Then only we can see it. The load call gives us back a promise object. 

```js
var result = gapi.client.load('youtube', 'v3');
console.log('Promise', result);
```

We can pass in a function to the `then` method. Like so.

```js
gapi.client.load('youtube', 'v3').then(function viewYoutubeResources(){
    console.log('Yay! Youtube has loaded');
}
```

Or you could directly pass a `callback` function to the load method.

```js
gapi.client.load('youtube', 'v3', function viewYoutubeResources(){
    console.log('Yay! Youtube has loaded');
});
```