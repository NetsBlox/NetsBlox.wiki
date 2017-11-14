# JSDoc

Using google closure compiler syntax

## Benefits
When defining actions for your custom service adding JSDocs can have a couple benefits:

- makes your code more readable and maintanable
- inputs are
    - validated (simple validations)
    - parsed to correct types
    - presence of non-optional inputs are enforced
    - proper simple feedback is provided for the user
- the descriptions are used to provide help for users [not implemented yet]

## How to add JSDocs

An example of a JSDoc block for the city RPC of geolocation service.
```
    /** 
     * Get the name of the city nearest to the given latitude and longitude.
     *
     * @param {Latitude} latitude latitude of the target location
     * @param {Longitude} longitude longitude of the target location
     * @returns {String} city name
     */

    GeoLocationRPC.city = function (latitude, longitude) {
```
JSDoc blocks should be close to the RPC/function definition.


Read more: [Annotations Guide](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler)

### Essential Tags

- @param {Type} **name** description sentence
    - optional param: @param {Type=} **name** description sentence
- @returns

### Supported Types

- Number
- Latitude
- Longitude
- String
- Array
- Date
- Object: which is only used for defning structured data (list of key-value pairs)
