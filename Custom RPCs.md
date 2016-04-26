# Overview
An RPC is a remote procedure call. In NetsBlox, RPC's are essentially REST-ful endpoints that the user can call by sending GET requests to these given endpoints. NetsBlox groups these RPC's into collections of RPC's which may share a purpose or execution context. In this guide, I will use "RPC" to designate the specific RPC or the general RPC collection.

At the time of this writing, there are a number of existing RPC examples:
- Google Maps (`StaticMap`)
- Earthquake data (`EarthQuakes`)
- Air Quality data (`AirQuality`)
- Key Value Store (`KVStore`)
- Trivia (`Trivia`)
- TicTacToe (`TicTacToe`)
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

In both types of RPC's the procedures accept two arguments, usually called `req` and `res`, which are the same as in [express](http://expressjs.com/) except with the additional attribute `netsbloxSocket` which can be used to send messages to the caller using his/her websocket connection. An example of this can be found in the `EarthQuakes` RPC.

## Interface
The return value of the main js file must have the following interface:
- `getPath` - Function returning the path of the RPC to be used for the endpoint (mounted on `/rpc`)
- `getActions` - Function returning an `Array<String>` of the supported actions/procedures provided by the given RPC collection.

# Custom RPC Blocks
After creating the server support for the given RPC, it is important to package the RPC calls up nicely so the students can use them more easily. This can be done by creating custom blocks (as normal in Snap!/NetsBlox) but using the raw `callRPC` block. The `callRPC` block is only available in dev mode. You can enter dev mode by holding *shift* and clicking on the Snap! logo in the top left of the NetsBlox IDE. Then, click on the last item in the dropdown and switch to the `Services` tab to get the `callRPC` block!

# First Steps with an RPC
## Server support
Creating the server support for a simple RPC can be done as follows (assuming \*nix shell starting at the project root):
```bash
cd src/server/rpc/procedures
mkdir HelloRPC
touch HelloRPC/HelloRPC.js
```

Next, open `HelloRPC/HelloRPC.js` and add the following code:
```javascript
var HelloRPC = {
    isStateless: true,
    getPath: function() { return '/hellorpc'; },
    getActions: function() { return ['hello']; }
};

// Add the 'hello' procedure
HelloRPC.hello = function(req, res) {
    res.send('world');
};

module.exports = HelloRPC;
```
Next, start your NetsBlox server with `DEBUG=NetsBlox:* npm start` and you should see

```
NetsBlox:RPCManager:info Adding route for /hellorpc
```

in some of the initial logs!

## Client support
Open a browser and navigate to your NetsBlox server address (default is `http://localhost:8080`). Switch to dev mode as described in the *Custom RPC Blocks* section and create a `callRPC` block (under the `Services` tab).

Click on the first dropdown menu and you should see `hellorpc` as one of the options. Next, select the second menu and you should receive a list of all valid actions for the rpc, in our case just `hello`. After selecting these, click on the block and you should see a dialog responding with "world"!.

Congrats, you have made your first custom RPC in NetsBlox!

## Experimental Features
One current issue with the NetsBlox server is that it is stateful. Ideally, it would be stateless as this would make it resilient to crashing and allow for easy horizontal scaling. To support this, I have been investigating providing RPC's with a `Storage` which is persisted in the database. A working example of this feature can be found in `KVStore`.

As this feature is experimental, proceed with caution. Ideally, this feature will be transparently provided to stateful RPC's.

