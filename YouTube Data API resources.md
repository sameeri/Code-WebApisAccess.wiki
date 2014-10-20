Here is the fiddle that you could work with. Just replace the `Api Key` with your own. (My key won't work, cause i delete them.)

[Code on JSFiddle](http://jsfiddle.net/sameeri/vec99ebq)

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

Each resource provides us a way to interact with the API. For example, using the `search` resource, we could perform searches. We could create a new `playlist` with the `playlists` resource and so on.

Each resource allows certain kinds of `operations`. The only way to know what you can do with a given resource is to read the `[Documentation](https://developers.google.com/youtube/v3/docs/)`. The documentation lists out all the resources with the supported operations.

In the YouTube Data API, the following operations represent `CRUD`.

|CRUD Operation|YouTube API Operation|
|--------------|----------------|
|CREATE|insert|
|RETRIEVE|list|
|UPDATE|update|
|DELETE|delete|

So, for example the following resources with the supported operations.

|Resource|Supported Operations|
|--------|--------------------|
|Search|list|
|Playlists|list, insert, update, delete|
|ChannelSections|list,insert, update, delete|
|Channels|list, update|
|VideoCategories|list|

A couple of resources have a different kind of operation notation. Like so `set`, `unset`.

|Resource|Supported Operations|
|--------|--------------------|
|Thumbnails|set|
|Watermarks|set, unset|
