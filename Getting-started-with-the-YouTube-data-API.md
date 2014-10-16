We are going to discover, interact and learn the YouTube Data API. This is our primary reference.

[YouTube Data API documentation](https://developers.google.com/youtube/v3/)

Before anything, we need an `API Key`.
 - Go to `developer console`.
 - Create a `Project`
 - Make a `public key`for a browser application. (We only need `Read Access`)
 - Give project access to YouTube Data API. In other words, set YouTube API access to `ON`. Note, this might be only needed if you are making `Write` requests.

If you do not understand the above steps, have never done it, then first read the [Getting ready to work with Google Apis](https://github.com/sameeri/Code-WebApisAccess/wiki/Getting-ready-to-work-with-Google-Apis) post.

Assuming you have done everything correctly, with an API Key, we can now access the API. There are two ways, we can do this.

1. Use a client library with your choice of programming language. For example JavaScript users could use the [Google API JavaScript Client library](https://github.com/sameeri/Code-WebApisAccess/wiki/The-Google-API-JS-Client-library).

2. Use a standard `HTTP URL`.
