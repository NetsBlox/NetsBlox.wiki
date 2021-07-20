## **Note: This documentation is now self-hosted! Documentation for the latest release can be found [here](https://editor.netsblox.org/docs/).**
## What are services?
NetsBlox provides users access to server side functionality through enabling users to make synchronous remote procedure calls (RPCs) which are grouped into "services". This enables users to
- gain access to real-world datasets including climate data from NOAA and weather data from OpenWeatherMap.
- use a variety of third-party APIs including Google Maps, ThingSpeak, ParallelDots, and Azure Translation
- leverage capabilities provided by NetsBlox itself such as cloud variables and cybersecurity capabilities!
Services have been designed to be simple to implement and include rich functionality including strict typing, help message generation, and message-sending capability.

## Are there different types of services?
At the time of this writing, there are three different types of services in NetsBlox:
- Native NetsBlox Services. These services are defined in JavaScript in NetsBlox itself. Most of the documentation in the wiki describes the creation of this type of service.
- User-Defined Services. These services are created using the `ServiceCreation` service from within NetsBlox.
- Auxiliary (Private) Services. These services are hosted by other servers and enable users or classes to have their own private services. An example can be found [here](https://github.com/NetsBlox/Custom-Python-Services).

A comparison of the different types of services is given below:
|   Service Type | Language | Available to all users? | Automated Tests | Can users use own API key? (if accessing a web API) | Can send messages to users? |
|---|---|---|---|---|---|
| Native | JavaScript | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| User-Defined Services | NetsBlox | :heavy_check_mark: | Maybe as a custom project? | :x: | :x: |
| Auxiliary Services | Any | No. Must be enabled for each user/group. | As supported by the language. | :x: | :x: |

## How can I contribute a native service?
If you are interested in contributing a (native) custom service back to NetsBlox (or in your own fork), I would recommend starting with the [simple example](./Hello-Custom-Services.md) and then checking out the [best practices](./Best-Practices-for-NetsBlox-Services).

For examples of existing services, check out the featured projects on https://netsblox.org or the [source code](https://github.com/NetsBlox/NetsBlox/blob/master/src/server/services/procedures/). Examples include:
- Google Maps (`google-maps`)
- Earthquake data (`earthquakes`)
- Air Quality data (`air-quality`)
- Cloud Variables (`cloud-variables`)
- Trivia (`trivia`)
- Connect N (`connect-n`)
- and more!

