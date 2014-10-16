Take a look at some of [`API Providers`](https://apigee.com/providers) through Apigee's web console. Industry leaders like **Google**, **Microsoft**, **Yahoo** have some sort of an API to provide a way to access their application data. Google Maps API, YouTube Data API, Twitter API are some of the most popular ones, that people talk about and use. The latest one i have heard about is an `Agriculture Data` API, developed by a company called 

Web APIs are common for internal applications usage too. That is, let's say a company has some application. It might depend on a Web API that is only known to the company. It is not publicly exposed. It's private. 

So, what exactly is a Web API? A `Web API` is an `interface`, through which developers can manipulate data. A Web API can be basically considered a data provider. Although, they might assist a developer to create, remove and update the data as well. It all depends.  Instead of being a library of any sort, a Web API can be used over the internet. Web APIs basically work with the semantic structure and workings of the HTTP protocol. Another common name for a Web API is `REST API`. Let's for simplicity sake, consider both of these as the same. Also, Web APIs are meant for developers.

A `Web API` is an interface for a developer to access `resources`. Let's say we are writing a BookStore company selling books. We have an online store where we sell our books.`Data driven applications` typically deal with CRUD operations on data items.  One of the data points of this application might be 'Books'. The concept of what a `Book` is to us, could be determined by engineers, product development team. We might be interested in creating, updating, deleting and retrieving 'Book information' through our system.  I think of a `resource` as a `concept`. A `Book` might be a resource. A `User` might be a resource. YouTube has a resource call `Playlist`. You can then, work with resources. You could create, retrieve, update and delete your `Book` data. 

Many applications in our company might want to use the same data. So what do we do? A typical approach would be to create an interface to do the mentioned activities. Then, all applications could use this interface. Such an interface can be a simple library or a Web API. But, simply put, Web API's are Awesome! The reason is they are technology independent. There could be different teams in our company who work on different technologies. One team might be loving `Ruby` and doing Rails applications. Another team might be inclined towards .NET and develop in `C#`. You get the idea. A Web API, since it works through `http`, can be consumed by any technology. Everyone understands http and there are libraries available to work with this protocol.

The next question is how do we interact with a Web API? The answer: through `http`. An essential part of working with Web AIPs, is a basic understanding of how `http` works. What's a HTTP request? What's a response? What are headers, verbs, and status codes. HTTP, is defined in [`RFC 2616`](http://www.w3.org/Protocols/rfc2616/rfc2616.html). You could treat it as a reference anytime.

You use the `HTTP Verbs` to indicate what kind of operation you would like to perform. Here's a map of http verbs to operations.

| HTTP VERB | Web API Operation |
------------| ------------------|
|GET|Retrieve|
|POST|Create|
|PUT|Update|
|DELETE|Delete|

`HTTP status codes` indicate the result of an operation. Whether everything went okay with a `200`, or something went bad, like a resource being not found with a `404`. Or something else needs to be done. Often, an error is accompanied by an error message. So that it helps the API user to do something about it.

Developers can use any technology to develop an API. Anyone else can use this API. All through HTTP, communication and data exchange happen. Often, the same concept could be represented in multiple ways. For example data could be represented in `JSON` and `XML`. A Web API user might want his data to be represented in XML. If support for XML exists, then the developer could very well use XML. The response body of a Web API request is returned then, as XML.

Most often, we would like to protect our data. We would want only certain people to use our data. We would like to restrict access. Almost all APIs use the notation of an `API Key`. An API key is provided to us by the API vendor.
If an API key is required to access a certain WEB API, without an API key, we would not be able to use the API.

Armed with this knowledge, let's go discover, explore & work with some popular Web APIs. 

