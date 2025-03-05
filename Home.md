### How to use Foundry REST API:

- Install the [Foundry VTT Module](https://github.com/JustAnotherIdea/foundryvtt-rest-api)
    
- Install and run the [Foundry REST Relay Server](https://github.com/JustAnotherIdea/foundryvtt-rest-api-relay)
    
- Download [Postman](https://www.postman.com/downloads/) and the import the [Postman API Test Collection](https://raw.githubusercontent.com/JustAnotherIdea/foundryvtt-rest-api-relay/main/Foundry%20REST%20API%20Documentation.postman_collection.json) to start testing endpoints.
    

---

Foundry REST API provides various API endpoints for fetchting and interacting with your foundry world data through a locally run node.js server that act as a relay.

## **Getting started guide**

`List the steps or points required to start using your APIs. Make sure to cover everything required to reach success with your API as quickly as possible.`

To start using the Foundry REST API, you need to -

`The points given below are from The Postman API's documentation. You can reference it to write your own getting started guide.`

- Have the relay server running on your local machine or at an address your foundry game can access.
    
- Have the url of your server (and port if running locally) set as the "WebSocket Relay URL" in the settings for the Foundry REST API module.
    
- Have somthing set as your "Token" in the module settings. This can be used to identify groups of foundry worlds. If we move to web hosting, this will be your API key.
    
- Endpoints other than /clients require a clientId parameter that matches a connected world.