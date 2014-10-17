This page is a `gist` of the available [documentation](https://developers.google.com/console/help/) for accessing the various Google Apis and using them in your app.

#### `Google Developer Console`

The [Developer console](https://console.developers.google.com) is an where we would start. Any registered Google user can access this console. The console is a web interface. It allows you to manage your projects.

![Developer console](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/developer%20console.GIF)

#### `Projects`

So what is a `Project`. A project is a collection of information telling Google how you are intending to use one or more of it's Apis, the Api keys that would be necessary, the team etc. It also lets you handle other stuff such as billing. The first step to use any Google Api, is to [`create a project`](https://console.developers.google.com/project).  When you create a project, you can now configure it with detailed information. What kind of an application you are intending to use a Google API for: Whether it would be used on a mobile platform, a user's browser etc. You would also like to configure the Api's themselves specifying which Apis to use. Api access management is done through Api Keys. Each project has a unqiue `Project Id`.

![Project properties](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/Project%20properties.GIF)

#### `Api Keys`

Since Google owns it's data, it has API access restriction mechanisms. Each Api request you make, has to have an API Key. Api Keys are managed at a project level.

Apis can be used in two ways.
 1. `Read` data 
 2. `Read/Write` data

There are two ways Google grant's access to an API.

1. Via a `Public Key`
2. Via an `OAuth 2.0 token`

You could generate multiple keys, for various kinds of applications.

![Project API Keys](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/Authentication.GIF)

See this post to actually create keys.

#### `Giving API Access to a Project`

Every project can have access to one or more Google Apis. You have to just turn them `ON` by going to the `APIs` section for that particular project in the developer console. Let's say you want to use the `YouTube Data Api` in your project, just turn it on. Easy Peasy!

![Apis section](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/apis.GIF)

![Turning on APIs](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/apis-2.GIF)

#### `Creating Keys`

Keys can be created very easily. Just go the `Credentials` portion of the `APIs & Auth` section. Time to create keys. Both OAuth 2.0 ClientIds and Public Keys can be generated here. 

You would however have to specify, what kind of an application (Android, Browser iOS, Server), the API would be accessed from.

![Create a Public Key](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/new%20key.GIF)

![Creating an OAuth 2.0 Client ID](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/OAuth%20Client%20ID.GIF)

Server side interactions need a special key. A `public-private key pair` is generated, when you choose a server option. It's the developer's responsibility to safegaurd the `private key`.

![Creating a Server key](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/Public-Private%20key.GIF)

#### Deleting and Regenerating keys

A developer also has the option of deleting an existing key or regenerate a key for an existing setting.

![Regenerate a key](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/regenrate%20key.GIF)

#### `Referers`

When you create a `Browser key`, you can specify which referers the API can be accessed from. If you don't specify any referer, then the API Key can be accessed from anywhere. Typically, you would want to add a referer to your domain. 

![Browser Key referers](https://github.com/sameeri/Code-WebApisAccess/blob/develop/resources/images/google/key%20for%20browser%20apps.GIF)

#### `Other Project Settings`

Each Google might have a limit on how many requests you can make per day. If your application makes a lot of calls to a certain API, then it might be time for you to consider buying the service. Billing is another project setting that you work come across in your Project settings. You could also monitor the usage of your application, Store your code or link a Github repo to your project.