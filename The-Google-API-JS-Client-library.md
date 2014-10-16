
Google provides a lot of `client libraries` for accessing the API using different languages. Whatever language you choose, the concepts should remain the same. For example, let's look at YouTube Data API support [libraries]((https://developers.google.com/youtube/v3/libraries)).

|Language Support|
|----------------|
|.NET|
|Java|
|JavaScript|
|PHP|
|Python|

If you are a JavaScript developer, you could use the [JS Client library](https://code.google.com/p/google-api-javascript-client/), instead of making plain HTTP requests. This facilitates some advantages. You could write code needed to do what you want and let the library worry about which url to use and how to set the url parameters. Also the JS client library works with both `promise` objects and callbacks. 

The client library for JavaScript, is located at [https://apis.google.com/js/client.js](https://apis.google.com/js/client.js). You can download this and use it in your application. Or maybe you are interested in seeing the source. You can get the [source code here](https://code.google.com/p/google-api-javascript-client/source/checkout).