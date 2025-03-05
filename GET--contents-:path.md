## **GET** /contents/:path

## Returns the contents of a folder or compendium

### Request

#### Request URL

```
localhost:3010/contents/:path?clientId=id
```

#### Request Headers

| Key | Value | Description |
| --- | ----- | ----------- |

#### Request Parameters

| Parameter Type | Key | Value | Description |
| -------------- | --- | ----- | ----------- |
| Query String Parameter | clientId | id | Auth token to connect to specific Foundry world |

### Response

#### Status: 200 OK

```json
{
  "requestId": "contents_1741128245165_ozvdn0b",
  "clientId": "foundry-rQLkX9c1U2Tzkyh8",
  "path": "Compendium.dnd5e.items",
  "entities": [
    {
      "uuid": "dnd5e.items.00BggOkChWztQx6R",
      "id": "00BggOkChWztQx6R",
      "name": "Studded Leather Armor +3",
      "img": "icons/equipment/chest/breastplate-rivited-red.webp",
      "type": "equipment"
    },
    {
      "uuid": "dnd5e.items.07R6JFioylOCpVoL",
      "id": "07R6JFioylOCpVoL",
      "name": "Frost Brand Scimitar",
      "img": "icons/skills/melee/strike-weapon-polearm-ice-blue.webp",
      "type": "weapon"
    },
    {
      "uuid": "dnd5e.items.09i8r1UmzDSKiZ9g",
      "id": "09i8r1UmzDSKiZ9g",
      "name": "Glaive +1",
      "img": "icons/weapons/polearms/halberd-crescent-glowing.webp",
      "type": "weapon"
    },
    {
      "uuid": "dnd5e.items.0E565kQUBmndJ1a2",
      "id": "0E565kQUBmndJ1a2",
      "name": "Dagger",
      "img": "icons/weapons/daggers/dagger-jeweled-purple.webp",
      "type": "weapon"
    },
    {
      "uuid": "dnd5e.items.0G5LSgbb5NTV4XC7",
      "id": "0G5LSgbb5NTV4XC7",
      "name": "Ioun Stone of Strength",
      "img": "icons/commodities/gems/gem-rough-cushion-blue.webp",
      "type": "equipment"
    },
    {
      "uuid": "dnd5e.items.0LVFLPmsu1b2vf8E",
      "id": "0LVFLPmsu1b2vf8E",
      "name": "Flail +1",
      "img": "icons/weapons/maces/flail-studded-grey.webp",
      "type": "weapon"
    },
    {
      "uuid": "dnd5e.items.0NoBBP3MMkvJlwZY",
      "id": "0NoBBP3MMkvJlwZY",
      "name": "Candle",
      "img": "icons/sundries/lights/candle-unlit-tan.webp",
      "type": "consumable"
    },
    {
      "uuid": "dnd5e.items.zibIgdxPz8QHSCg6",
      "id": "zibIgdxPz8QHSCg6",
      "name": "Vicious Pike",
      "img": "icons/weapons/polearms/halberd-crescent-stone-worn.webp",
      "type": "weapon"
    }
  ]
}
```


