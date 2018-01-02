# Overview
NetsBlox provides users access to server side functionality (including access to third-party APIs) through enabling users to make synchronous remote procedure calls (RPCs) which are grouped into "services". In NetsBlox, RPC's are essentially REST-ful endpoints that the user can call by sending HTTP requests to these given endpoints.

At the time of this writing, there are a number of existing examples of services:
- Google Maps (`google-maps`)
- Earthquake data (`earthquakes`)
- Air Quality data (`air-quality`)
- Key Value Store (`key-value-store`)
- Trivia (`trivia`)
- Connect N (`connect-n`)
- and more!

# Server RPC Support
Services can be found in `src/server/rpc/procedures/` and follow the structure `<service-name>/<service-name>.js` where `<service-name>` is the hyphenated, lowercase name of the service.

## Types of Services
In NetsBlox, there are two types of Services: `Stateful` and `Stateless`. **Stateful** services are instantiated for each room (virtual network in NetsBlox - equivalent to the project) and can maintain state for the given room. Examples include:
- TicTacToe
- SimpleHangman
- GoogleMaps

**Stateful** Services follow the [prototype](http://devproconnections.com/javascript/how-work-javascripts-prototyping-patterns) pattern where the main js file for the service (`<service-name>/<service-name>.js`) returns the constructor for the service. This constructor is used to instantiate the service context for each caller's room.

**Stateless** Services, as the name suggests, do not maintain state for the calling room. Examples are:
- Earthquakes
- Trivia

However, it is important to recognize that **stateless** is only referring to state maintained *relative to the caller's room*. In other words, "stateless" services can still maintain their own state - it simply will be a globally shared state. Examples include:
- Key Value Store

**Stateless** Services are simpler than **stateful** services as they simply return an object which provides all the desired functionality (rather than creating a constructor to instantiate a service context for each room). 

# First Steps with a new Service
## Server support
Creating the server support for a simple service can be done as follows (assuming \*nix shell starting at the project root):
```bash
cd src/server/rpc/procedures
mkdir hello-world
touch hello-world/hello-world.js
```

Next, open `hello-world/hello-world.js` and add the following code:
```javascript
var HelloService = {};

// Add the 'hello' procedure
HelloService.hello = function() {
    return 'world';
};

module.exports = HelloService;
```
Next, start your NetsBlox server with `DEBUG=netsblox:* npm start` and you should see

```
netsblox:rpc-manager:info Adding route for /hello-world
```

in some of the initial logs!

## Client support
Open a browser and navigate to your NetsBlox server address (default is `http://localhost:8080`). Switch to the `Network` tab and create a `callRPC` block.

Click on the first dropdown menu and you should see `HelloWorld` as one of the options. Next, select the second menu and you should receive a list of all valid actions for the rpc, in our case just `hello`. After selecting these, click on the block and you should see a dialog responding with "world"!.

Congrats, you have made your first custom service in NetsBlox!

## Argument Names
In both types of services the arguments defined for the function are used as the interface for the rpc (and the argument names are exposed as hint text to the end user). That being said, it is important that the argument names are meaningful for the end user. For example, if your function requires two inputs arguments, latitude and longitude, use `latitude` and `longitude` -> not `lat`, `lng`; it is important that the arguments are obvious to novice users.

## Descriptions and Input Validation
RPC Annotations can be used to automatically validate user inputs, enforce required arguments and provide help messages to the end user. More information about these can be found [here](https://github.com/NetsBlox/NetsBlox/wiki/RPC-Annotations)

## Testing the Service Interfaces
One important thing in designing NetsBlox services is to ensure that we don't break backwards compatibility with user projects. To prevent breaking backwards compatibility by breaking the method signatures of RPCs, we have tests which verify that the method signature is what is expected. These tests are available [here](https://github.com/NetsBlox/NetsBlox/blob/master/test/server/rpc/procedures/).

## Conditional Loading of Services
Sometimes services have system dependencies such as environment variables. This can be supported by adding a method called `isSupported` which returns `true` if the service should be loaded and `false` if not.

## Sending messages to sender
Sockets can be accessed using `this.socket` in the rpc function. This allows the rpc to trigger messages to be sent to the given user (or the user's room, etc) by invoking the `send` method. Examples of this can be found in the [battleship](https://github.com/NetsBlox/NetsBlox/blob/master/src/server/rpc/procedures/battleship/battleship.js#L37-L63) and [trivia](https://github.com/NetsBlox/NetsBlox/blob/master/src/server/rpc/procedures/trivia/trivia.js#L27-L61) services. 

It is also worth noting that the `this.socket` value corresponds to the last sender. That is, if the function is asynchronous, you will want to assign the `this.socket` value to another variable (conventionally named `socket`) at the beginning of the function then accessing it that way. Accessing `this.socket` in the callback of an async function could otherwise be resolved to another user's socket if the rpc has received another request before the current one resolves. This is done in the above example from the trivia service.

## Experimental Features
One current issue with the NetsBlox server is that it is stateful. Ideally, it would be stateless as this would make it resilient to crashing and allow for easy horizontal scaling. To support this, I have been investigating providing RPC's with a `Storage` which is persisted in the database. A working example of this feature can be found in `key-value-store`.

