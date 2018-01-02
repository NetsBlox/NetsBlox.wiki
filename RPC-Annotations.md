# RPC Annotations

RPC annotations use the google closure compiler syntax to
- validate RPC inputs
    - cast to correct type
    - enforce required (non-optional) inputs
    - uniform error reporting for invalid inputs (to the end user)
- populate the "help" messages for the end user
- make your code more readable and maintainable

## How to add RPC Annotations

An example of an annotation block for the city RPC of geolocation service.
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
Annotation blocks should be close to the RPC/function definition.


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
