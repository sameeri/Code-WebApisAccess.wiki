We are going to discover, interact and learn the YouTube Data API. This is our primary reference.

[YouTube Data API documentation](https://developers.google.com/youtube/v3/)

Before anything, we need an `API Key`.
 - Go to `developer console`.
 - Create a `Project`
 - Make a `public key` (We only need `Read Access`)
 - Give project access to YouTube Data API. In other words, set YouTube API access to `ON`. Note, this might be only needed if you are making `Write` requests.

If you do not understand the above steps, have never done it, then first read the [Getting ready to work with Google Apis](https://github.com/sameeri/Code-WebApisAccess/wiki/Getting-ready-to-work-with-Google-Apis) post.

Assuming you have done everything correctly, with an API Key, we can now access the API. There are two ways, we can do this.

1. Use the [JS Client library](https://code.google.com/p/google-api-javascript-client/). 
Google provides a lot of [`client libraries`](https://developers.google.com/youtube/v3/libraries) for accessing the API using different languages. We shall be using JavaScript. Whatever language you choose, the concepts should remain the same. The client library for JavaScript, is located at [https://apis.google.com/js/client.js](https://apis.google.com/js/client.js). You can download this and use it in your application. Or maybe you are interested in seeing the source. You can get the source [here](https://code.google.com/p/google-api-javascript-client/source/checkout).

2. Use a standard `HTTP URL`.


### Table of Contents
[The various `resources` of the YouTube Data API](https://github.com/sameeri/Code-WebApisAccess/wiki/YouTube-Data-API-resources)

[Interacting with the `Search` resource](https://github.com/sameeri/Code-WebApisAccess/wiki/Interacting-with-the-Search-resource)

###Resources

https://developers.google.com/youtube/v3/getting-started

https://developers.google.com/api-client-library/javascript/start/start-js

https://developers.google.com/console/

https://developers.google.com/console/help/

https://developers.google.com/youtube/v3/docs/search/list

https://developers.google.com/api-client-library/javascript/reference/referencedocs