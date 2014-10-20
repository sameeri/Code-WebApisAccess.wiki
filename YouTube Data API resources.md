Our very first exercise is to work with the Google Api JS client library.

Here is the fiddle that you could work with. Just replace the `Api Key` with your own. (My key won't work, cause i delete them.)

[Code on JSFiddle](http://jsfiddle.net/sameeri/vec99ebq)

YouTube Data API has a lot of `resources` that we could work with.

[https://developers.google.com/youtube/v3/getting-started#resources](https://developers.google.com/youtube/v3/getting-started#resources) lists all the resources.

We can observe these resources using the `gapi` library.

```js
gapi.client.load('youtube', 'v3').then(function viewYoutubeResources()  
    console.log('Youtube API', gapi.client.youtube); 
   // Awesome! We could just print out the resources..using lodash or underscore
    var resources = _.keys(gapi.client.youtube);
    console.log(resources);
});

```