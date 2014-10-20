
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
