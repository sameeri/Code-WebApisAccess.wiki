Every Web API is meant to be used via `HTTP`. Luckily we have client libraries to interact with Google APIs for different platforms. 

The Client library does the dirty work for us such as 
  - Setting up the correct URL
  - Setting up the parameters correctly
  - Validating the given parameters, before a request is made
  - Making a HTTP request
  - Waiting for the request to finish and providing results

However, we might not be so lucky with other APIs. To learn how to access an API from anywhere, we should be able to understand the HTTP way of accessing APIs.

Every platform has support to make HTTP requests. This is very common, since HTTP is by far, the largest used protocol.

Since Web API `endpoints` are plain `URLs` with `query parameters`, we can use any `http client` to access a Web API. That means, this includes a browser too. So, we should be able to access a YouTube Search resource via the browser, if we construct the URL appropriately. Below is a request made to the YouTube Data API using a browser.

*Include [Image] here*

Using JavaScript, in the browser, we could use an `XMLHttpRequest` object or use a library like `jQuery` to make an `ajax` request.

[JSFiddle code] demonstrating the same.