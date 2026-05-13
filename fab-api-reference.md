# Card Details API

Retrieve comprehensive data for a specific Flesh and Blood card using its unique identifier.

### Visual Reference
The following API retrieves data corresponding to the physical card attributes.

<p align="center">
  <img src="https://content.fabrary.net/cards/ARC159.webp" alt="Command and Conquer ARC159" width="300">
  <br>
  <em>Figure 1: Command and Conquer ARC159.</em>
</p>

## GET /v1/cards/{card_id}

### Path Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `card_id` | string | The unique collector number of the card (e.g., `ARC159`). |

### Response Samples

**Status 200: Success**

```json
{
  "card_id": "ARC159",
  "name": "Command and Conquer",
  "set_code": "ARC",
  "rarity": "majestic",
  "type": "action",
  "sub_type": "attack",
  "stats": {
    "cost": 2,
    "defense": 3,
    "attack": 6,
    "resource": 1
  },
  "text": "Defense reactions can't be played to Command and Conquer's chain link. If Command and Conquer hits a hero, destroy all cards in their arsenal."
}
```

### Status 404: Not Found

```json
  {
  "error": "Card not found",
  "message": "The requested card_id 'invalid-id' does not exist."
  }
```

### Response Schema
| Property | Type | Description |
| :--- | :--- | :--- |
| `card_id` | string | Unique collector number used for URL routing. |
| `set_code` | string | The alphanumeric identifier for the card's expansion set. |
| `stats` | object | Numerical values representing the card's in-game attributes. |
| `text` | string | The verbatim rules text and keyword abilities. |