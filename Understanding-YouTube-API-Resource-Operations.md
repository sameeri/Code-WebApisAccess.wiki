Each resource provides us a way to interact with the API. For example, using the `search` resource, we could perform searches. We could create a new `playlist` with the `playlists` resource and so on.

Every resource allows certain kinds of `operations`. The only way to know what you can do with a given resource is to read the `[Documentation](https://developers.google.com/youtube/v3/docs/)`. The documentation lists out all the resources with the supported operations.

In the YouTube Data API, the following operations represent `CRUD`. The API operation translates to an http operation when an actual request is made, following the conventions of a standard REST API.

|CRUD Operation|YouTube API Operation|HTTP Operation|
|--------------|---------------------|--------------|
|CREATE|insert|POST|
|RETRIEVE|list|GET|
|UPDATE|update|PUT|
|DELETE|delete|DELETE|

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

So let's work with the API itself to identify the resources and their operations.

You can play with the code at [fiddle](http://jsfiddle.net/sameeri/tr06gLwu/)

The `keys` of the Youtube API object represent resources.
Each resource is associated with another object specifying the resource operations.
Resource operations should be functions. Let's build such a structure out using lodash.

```js
gapi.client.load('youtube', 'v3').then(function viewYoutubeResources(){    
   // We could print out the resources and their opearations..using lodash 

    var resources = _.keys(gapi.client.youtube);
    
    var resourceOperations = _.map(resources, function buildMap(resource){
        var operations = _.keys(gapi.client.youtube[resource]);
        console.log('Resource:', resource);
        console.log('Opeartions:', operations);
        
        return {
            'resource': resource,
            'operations': operations
        };
    });
       
    console.log(JSON.stringify(resourceOperations));
});
```
In the console, we should be able to see such an object.

```json
[{"resource":"activities","operations":["insert","list"]},{"resource":"kB","operations":["servicePath","parameters"]},{"resource":"channelBanners","operations":["insert"]},{"resource":"channelSections","operations":["delete","insert","list","update"]},{"resource":"channels","operations":["list","update"]},{"resource":"guideCategories","operations":["list"]},{"resource":"i18nLanguages","operations":["list"]},{"resource":"i18nRegions","operations":["list"]},{"resource":"liveBroadcasts","operations":["bind","control","delete","insert","list","transition","update"]},{"resource":"liveStreams","operations":["delete","insert","list","update"]},{"resource":"playlistItems","operations":["delete","insert","list","update"]},{"resource":"playlists","operations":["delete","insert","list","update"]},{"resource":"search","operations":["list"]},{"resource":"subscriptions","operations":["delete","insert","list"]},{"resource":"thumbnails","operations":["set"]},{"resource":"videoCategories","operations":["list"]},{"resource":"videos","operations":["delete","getRating","insert","list","rate","update"]},{"resource":"watermarks","operations":["set","unset"]}] 
```

Now that we know resources, their operations, we can start working with a resource. The easiest of all the resources is the `search` resource.