# Api Consumer

The `ApiConsumer` is a superclass that helps you in creating services that are mainly about consuming data from a third party provider. ApiConsumer provides severals helpers and auto handles processes such as

- Caching external calls to third party providers
- Naming the endpoint
- Receiving and handling image buffers
- Artificially slowing down message sending to the user
- Auto aggergate results from multiple endpoints

## Concepts
There are two important concepts worth explaining.

1. Query Options: is an object or an array of objects (if you want agregated results from multiple endpoints) including istructions about the request to the server. it is then used by `_requestData` or `_requestImage` to query the provider.

```
queryOptions = {
    queryString: the unique query string for this request
    baseUrl: {string} representing the base url of the target api
    method: {string} html action: 'GET', 'POST', etc
    body: if posting, this is the place to indicate the body
    headers: {object} a key value dictionary of headers
    json: {boolean} to indicate if the response is json or not. default: true
```
2. Parser Functions: these are functions provided by the user of the class that should transform, filter, aggregate, and clean the response from the provider to simple (key value pairs with max depth of 2), understandable JSON objects presentable to NetsBlox users. Different methods in ApiConsumer expect such functions.

## Methods

Here are a few helpers to get you started with using ApiConsumer

- `_sendStruct`: queries the provider and sends the response in form of a list of structured data to the caller.
_ `_sendMsgs`:  same as `_sendStruct` but sends messages back instead of returning a single list.
- `_sendImage`: used for sending images that can be used as costumes to the caller.
- `_sendAnser`: allows you to send a query the response for a single answer to return to the user.
- `_stopMsgs`: stops sending of the queued messages.

Some of the underlying methods could also be directly used to further customize the response.

- `_requestData`
- `_requestImage`


## Examples
