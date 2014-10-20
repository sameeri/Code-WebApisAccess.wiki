Note: You can find the code discussed in this fiddle, [http://jsfiddle.net/sameeri/vdm29o8k](http://jsfiddle.net/sameeri/vdm29o8k).

Our references for the `Search` resource are 

- [https://developers.google.com/youtube/v3/docs/search](https://developers.google.com/youtube/v3/docs/search)
- [https://developers.google.com/youtube/v3/docs/search/list](https://developers.google.com/youtube/v3/docs/search/list)

With the search resource, you can exactly do the thing that the name specifies - "Perform a Search operation".
You can search for a video, channel, playlist by specifying search `parameters`. The result gives us back information about the thing we've searched for.
Let's first notice what the search resource can do.

```js
gapi.client.load('youtube', 'v3').then(function makeASearchRequest(){   
     console.log(gapi.client.youtube.search);
});
```
#### `Operations & Required Parameters`

The search resource can perform a list operation. We can invoke the `search.list`, when the gapi has loaded.
Since list is a function, we need to pass in parameters. So what parameters should we be passing. Let's pass nothing and see how the resource behaves.  

```js
gapi.client.load('youtube', 'v3').then(function makeASearchRequest(){
    gapi.client.youtube.search.list({}).execute();
}); 
```

If we observe the `Network` tab of the `Developer's console`, we would be seeing an `http error`, with such a response.
   
```json
 {
 "error": {
  "errors": [
   {
    "domain": "global",
    "reason": "required",
    "message": "Required parameter: part",
    "locationType": "parameter",
    "location": "part"
   }
  ],
  "code": 400,
  "message": "Required parameter: part"
 }
}
```

So `part` is a `required parameter`. We have to include it.

We have to constantly verify the documentation to get familiarized with a resource to better work with it.

The `part` parameter can take values `id` and `snippet`.

|Parameter|Required|Values|
|---------|--------|------|
|part|yes|'id'/ 'snippet'|
    
```js
gapi.client.load('youtube', 'v3').then(function makeASearchRequest(){
    gapi.client.youtube.search.list({part:'id'}).execute();
    gapi.client.youtube.search.list({part:'snippet'}).execute();
    gapi.client.youtube.search.list({part:'id, snippet'}).execute();
}); 
```

#### `Optional Parameters`

#### `Result`