# Overview
An RPC is a remote procedure call. In NetsBlox, RPC's are essentially REST-ful endpoints that the user can call by sending GET requests to these given endpoints. NetsBlox groups these RPC's into collections of RPC's which may share a purpose or execution context. In this guide, I will use "RPC" to designate the specific RPC or the general RPC collection.

At the time of this writing, there are a number of existing RPC examples:
- Google Maps (`google-maps`)
- Earthquake data (`earthquakes`)
- Air Quality data (`air-quality`)
- Key Value Store (`key-value-Store`)
- Trivia (`trivia`)
- Connect N (`connect-n`)
- and more!

# Server RPC Support
As stated above, RPC's are endpoints on the server which the client can send GET requests to invoke the given function/procedure. These RPCs can be found in `src/server/rpc/procedures/` and follow the structure `<RPC_NAME>/<RPC_NAME>.js` where `<RPC_NAME>` is the name of the given RPC.

## Types of RPC's
In NetsBlox, there are two types of RPC's: `Stateful` and `Stateless`. **Stateful** RPC's are instantiated for each room (virtual network in NetsBlox - equivalent to the project) and can maintain state for the given room. Examples include:
- TicTacToe
- SimpleHangman
- StaticMap

**Stateful** RPC's follow the [prototype](http://devproconnections.com/javascript/how-work-javascripts-prototyping-patterns) pattern where the main js file for the RPC (`<RPC_NAME>/<RPC_NAME>.js`) returns the constructor for the RPC. This constructor is used to instantiate the RPC contexts for each caller's room.

**Stateless** RPC's, as the name suggests, do not maintain state for the calling room. Examples are:
- Earthquake data
- Trivia

However, it is important to recognize that **stateless** is only referring to state maintained *relative to the caller's room*. In other words, "stateless" RPC's can still maintain their own state - it simply will be a globally shared state. Examples include:
- Key Value Store
- PubSub

**Stateless** RPC's are simpler than **stateful** RPC's as they simply return an object which provides all the desired functionality (rather than creating a constructor to instantiate an RPC context for each room). However, to designate that they are stateless, they must have the attribute `isStateless` set to `true` in this object.

# First Steps with an RPC
## Server support
Creating the server support for a simple RPC can be done as follows (assuming \*nix shell starting at the project root):
```bash
cd src/server/rpc/procedures
mkdir hello-world
touch hello-world/hello-world.js
```

Next, open `hello-world/hello-world.js` and add the following code:
```javascript
var HelloRPC = {};

// Add the 'hello' procedure
HelloRPC.hello = function() {
    return 'world';
};

module.exports = HelloRPC;
```
Next, start your NetsBlox server with `DEBUG=netsblox:* npm start` and you should see

```
netsblox:rpc-manager:info Adding route for /hello-rpc
```

in some of the initial logs!

## Client support
Open a browser and navigate to your NetsBlox server address (default is `http://localhost:8080`). Switch to the `Network` tab and create a `callRPC` block.

Click on the first dropdown menu and you should see `HelloWorld` as one of the options. Next, select the second menu and you should receive a list of all valid actions for the rpc, in our case just `hello`. After selecting these, click on the block and you should see a dialog responding with "world"!.

Congrats, you have made your first custom RPC in NetsBlox!

## Experimental Features
One current issue with the NetsBlox server is that it is stateful. Ideally, it would be stateless as this would make it resilient to crashing and allow for easy horizontal scaling. To support this, I have been investigating providing RPC's with a `Storage` which is persisted in the database. A working example of this feature can be found in `key-value-store`.

## Sending messages to sender
Sockets can be accessed using `this.socket` in the rpc function. This allows the rpc to trigger messages to be sent to the given user (or the user's room, etc) by invoking the `send` method. Examples of this can be found in the [battleship](https://github.com/NetsBlox/NetsBlox/blob/master/src/server/rpc/procedures/battleship/battleship.js#L37-L63) and [trivia](https://github.com/NetsBlox/NetsBlox/blob/master/src/server/rpc/procedures/trivia/trivia.js#L27-L61) services. 

It is also worth noting that the `this.socket` value corresponds to the last sender. That is, if the function is asynchronous, you will want to assign the `this.socket` value to another variable (conventionally named `socket`) at the beginning of the function then accessing it that way. Accessing `this.socket` in the callback of an async function could otherwise be resolved to another user's socket if the rpc has received another request before the current one resolves. This is done in the above example from the trivia service.

## Argument Names
In both types of RPC's the arguments defined for the function are used as the interface for the rpc (and the argument names are exposed as hint text to the end user). That being said, it is important that the argument names are meaningful for the end user. For example, if your function requires two inputs arguments, latitude and longitude, use `latitude` and `longitude` -> not `lat`, `lng`; it is important that the arguments are obvious to novice users.