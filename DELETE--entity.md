## **DELETE** /entity

## Deletes an entity from Foundry

### Request

#### Request URL

```
localhost:3010/entity/:uuid?clientId=id
```

#### Request Headers

| Key | Value | Description |
| --- | ----- | ----------- |

#### Request Parameters

| Parameter Type | Key | Value | Description |
| -------------- | --- | ----- | ----------- |
| Query String Parameter | clientId | id | Auth token to connect to specific Foundry world |

#### Request Payload

```json
{}
```

### Response

#### Status: 200 OK

```json
{
    "requestId": "delete_1741128863204_waoz8h8",
    "clientId": "foundry-rQLkX9c1U2Tzkyh8",
    "uuid": "Actor.bGTFSQJZCIYycF7W",
    "message": "Entity successfully deleted"
}
```


