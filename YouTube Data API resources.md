Note: All the code can be found here [(http://jsfiddle.net/sameeri/vec99ebq)](http://jsfiddle.net/sameeri/vec99ebq)

Okay! Once, we have successfully loaded the youtube api, we would like to go ahead and work with it. But what's available for us?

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

In the `console` we should see an array of the resource names.

```json
["activities", "kB", "channelBanners", "channelSections", "channels", "guideCategories", "i18nLanguages", "i18nRegions", "liveBroadcasts", "liveStreams", "playlistItems", "playlists", "search", "subscriptions", "thumbnails", "videoCategories", "videos", "watermarks"]
```

Now that we know resources, we can do something with them. 