## Protocol
* Your bot will receive a [PlayerView](#playerview-object) over standard input, encoded in one line of JSON, once per turn.
* It must then respond with a [PlayerAction](#playeraction-object) over standard output, again in one line of JSON.
* If your bot ever receives a line that isn't valid JSON, you can interpret that as the game being over and your bot must then exit.
* If your bot ever outputs an invalid move, it will be disqualified and lose the game.

## Data Structures
### PlayerView Object
| Property | Type | Description |
| -------- | ---- | ----------- |
| Seed     | Integer | A number your bot must use when initializing any PRNG, so that it acts deterministically. This number will be the same for each turn. The value will be between -2,147,483,648 and 2,147,483,647 inclusive. |
| DeckCount | Integer | How many cards remain in the deck. The game ends when the last card is drawn. |
| Hand | Array<[Card](#card-object)> | Which cards are currently in your hand. Newly drawn cards are inserted at the end of the array. |
| PlayerExpeditions | Map<[CardColor](#cardcolor-enum), Array<[Card](#card-object)>> | For each color, which cards have you previously played into an expedition. They are sorted with most recently played last, so by ascending value.
| OpponentExpeditions | Map<[CardColor](#cardcolor-enum), Array<[Card](#card-object)>> | For each color, which cards has your opponent played into an expedition. Same ordering as PlayerExpeditions. |
| Discarded | Map<[CardColor](#cardcolor-enum), Array<[Card](#card-object)>> | For each color, which cards remain discarded in the middle. The top of each discard pile is the last card in each array. |
| LastAction | [PlayerAction](#playeraction-object)? | Your opponent's last action, or `undefined` if you are taking the very first turn. |

### Card Object
| Property | Type | Description |
| -------- | ---- | ----------- |
| Color | [CardColor](#cardcolor-enum) | Expedition color of this card. |
| Value | [CardValue](#cardvalue-enum) | Identifies the numerical value of this card, or if it is a wager. |

### CardColor Enum
| Value | Description |
| ----- | ----------- |
| `"Red"` | Red expedition. |
| `"Green"` | Green expedition. |
| `"Blue"` | Blue expedition. |
| `"White"` | White expedition. |
| `"Yellow"` | Yellow expedition. |
| `"Purple"` | Optional purple expedition, for longer games. |

### CardValue Enum
| Value | Description |
| ----- | ----------- |
| `"Wager"` | A wager card, each color has three. |
| `"Two"` | A card with value 2. |
| `"Three"` | A card with value 3. |
| `"Four"` | A card with value 4. |
| `"Five"` | A card with value 5. |
| `"Six"` | A card with value 6. |
| `"Seven"` | A card with value 7. |
| `"Eight"` | A card with value 8. |
| `"Nine"` | A card with value 9. |
| `"Ten"` | A card with value 10. |

### PlayerAction Object
| Property | Type                  | Description                              |
| -------- | --------------------- | ---------------------------------------- |
| PlayedCard | [Card](#card-object) | The card from your hand you will either discard or play to an expedition. |
| Discarded | Boolean | If true, the played card will be discarded. Otherwise, it will be played to the expedition of its color. |
| DrawnCard | [Card](#card-object)? | Either a card from the top of a discard pile that you wish to draw, or null to draw blindly from the deck. |

## Example
### PlayerView
Here's an example [PlayerView](#playerview-object), with some formatting applied:

```json
{
    "Seed": -350347962,
    "DeckCount": 10,
    "Hand": [
        { "Color": "Red", "Value": "Three" },
        { "Color": "White", "Value": "Two" },
        { "Color": "White", "Value": "Wager" },
        { "Color": "Blue", "Value": "Six" },
        { "Color": "Blue", "Value": "Wager" },
        { "Color": "Green", "Value": "Nine" },
        { "Color": "Blue", "Value": "Five" },
        { "Color": "Red", "Value": "Two" }
    ],
    "PlayerExpeditions": {
        "Red": [
            { "Color": "Red", "Value": "Nine" }
        ],
        "Green": [
            { "Color": "Green", "Value": "Wager" },
            { "Color": "Green", "Value": "Four" },
            { "Color": "Green", "Value": "Ten" }
        ],
        "Blue": [
            { "Color": "Blue", "Value": "Two" },
            { "Color": "Blue", "Value": "Four" },
            { "Color": "Blue", "Value": "Seven" },
            { "Color": "Blue", "Value": "Nine" },
            { "Color": "Blue", "Value": "Ten" }
        ],
        "White": [
            { "Color": "White", "Value": "Wager" },
            { "Color": "White", "Value": "Four" },
            { "Color": "White", "Value": "Five" },
            { "Color": "White", "Value": "Nine" }
        ],
        "Yellow": [
            { "Color": "Yellow", "Value": "Four" },
            { "Color": "Yellow", "Value": "Nine" },
            { "Color": "Yellow", "Value": "Ten" }
        ]
    },
    "OpponentExpeditions": {
        "Red": [
            { "Color": "Red", "Value": "Wager" },
            { "Color": "Red", "Value": "Eight" }
        ],
        "Green": [
            { "Color": "Green", "Value": "Wager" },
            { "Color": "Green", "Value": "Seven" }
        ],
        "Blue": [
            { "Color": "Blue", "Value": "Wager" },
            { "Color": "Blue", "Value": "Wager" }
        ],
        "White": [
            { "Color": "White", "Value": "Six" },
            { "Color": "White", "Value": "Eight" }
        ],
        "Yellow": [
            { "Color": "Yellow", "Value": "Three" },
            { "Color": "Yellow", "Value": "Six" },
            { "Color": "Yellow", "Value": "Eight" }
        ]
    },
    "Discarded": {
        "Red": [],
        "Green": [],
        "Blue": [
            { "Color": "Blue", "Value": "Three" }
        ],
        "White": [
            { "Color": "White", "Value": "Three" }
        ],
        "Yellow": [
            { "Color": "Yellow", "Value": "Wager" },
            { "Color": "Yellow", "Value": "Wager" },
            { "Color": "Yellow", "Value": "Two" },
            { "Color": "Yellow", "Value": "Seven" },
            { "Color": "Yellow", "Value": "Five" }
        ]
    },
    "LastAction": {
        "PlayedCard": { "Color": "Yellow", "Value": "Five" },
        "Discarded": true,
        "DrawnCard": { "Color": "Red", "Value": "Wager" }
    }
}
```

### PlayerAction
A valid [PlayerAction](#playeraction-object) that might be written in response, which discards the White Two and draws from the deck:

```json
{"PlayedCard":{"Color":"White","Value":"Two"},"Discarded":true}
```

Alternatively, to draw the Blue Three:

```json
{"PlayedCard":{"Color":"White","Value":"Two"},"Discarded":true,"DrawnCard":{ "Color": "Blue", "Value": "Three" }}
```