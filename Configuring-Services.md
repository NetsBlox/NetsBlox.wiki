## **Note: This documentation is now self-hosted! Documentation for the latest release can be found [here](https://editor.netsblox.org/docs/).**
Some of the NetsBlox services, such as GoogleMaps, require a default API key to be provided on the deployment to be available. Requests to these services will then use the default API key if the user does not have any API keys defined for him/herself or for the group/class.

If you don't mind viewing the source code, the keys (and links to set up an API key) can be found [here](https://github.com/NetsBlox/NetsBlox/blob/master/src/server/services/procedures/utils/api-key.js#L22-L75). All API keys can be set by setting the corresponding environment variable. The environment variable is either generated automatically by converting the name to all caps and replacing spaces with underscores (eg, "Google Maps" -> "GOOGLE_MAPS_KEY") or is is listed in the referenced code snippet as the third value passed to `ApiKey`. For example, "The Movie Database" is set using "TMDB_API_KEY".

## Services with Required API Keys
- **GoogleMaps** requires
- **NASA**
- **AirQuality** (requires Air Now API key)
- **Translation** (requires Azure Translation key)
- **Geolocation** (requires Google Maps API key)
- **Twitter**
- **Weather** (requires Open Weather Map key)
- **ParallelDots**
- **Pixabay**
- **MovieDB** (requires The Movie DB key)
- **Traffic** (requires BingTraffic API key)
- **Smithsonian** (alpha; requires Data.gov key)
- **NewYorkPublicLibrary** (alpha)