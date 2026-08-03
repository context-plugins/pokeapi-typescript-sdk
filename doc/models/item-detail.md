
# Item Detail

*This model accepts additional fields of type unknown.*

## Structure

`ItemDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `cost` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `flingPower` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `flingEffect` | [`ItemFlingEffectSummary`](../../doc/models/item-fling-effect-summary.md) | Required | - |
| `attributes` | [`Attribute[]`](../../doc/models/attribute.md) | Required, Read-only | - |
| `category` | [`ItemCategorySummary`](../../doc/models/item-category-summary.md) | Required | - |
| `effectEntries` | [`ItemEffectText[]`](../../doc/models/item-effect-text.md) | Required, Read-only | - |
| `flavorTextEntries` | [`ItemFlavorText[]`](../../doc/models/item-flavor-text.md) | Required, Read-only | - |
| `gameIndices` | [`ItemGameIndex[]`](../../doc/models/item-game-index.md) | Required, Read-only | - |
| `names` | [`ItemName[]`](../../doc/models/item-name.md) | Required, Read-only | - |
| `heldByPokemon` | [`HeldByPokemon[]`](../../doc/models/held-by-pokemon.md) | Required, Read-only | - |
| `sprites` | [`Sprites`](../../doc/models/sprites.md) | Required, Read-only | - |
| `babyTriggerFor` | [`BabyTriggerFor`](../../doc/models/baby-trigger-for.md) | Required, Read-only | - |
| `machines` | [`Machine[]`](../../doc/models/machine.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ItemDetail } from 'pok-apilib';

const itemDetail: ItemDetail = {
  id: 246,
  name: 'name4',
  flingEffect: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  attributes: [
    {
      name: 'countable',
      url: 'https://pokeapi.co/api/v2/item-attribute/1/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  category: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  effectEntries: [
    {
      effect: 'effect8',
      shortEffect: 'short_effect8',
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  flavorTextEntries: [
    {
      text: 'text2',
      versionGroup: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  gameIndices: [
    {
      gameIndex: 32,
      generation: {
        name: 'name0',
        url: 'url4',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  names: [
    {
      name: 'name0',
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  heldByPokemon: [
    {
      pokemon: {
        name: 'gloom',
        url: 'https://pokeapi.co/api/v2/pokemon/44/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      versionDetails: [
        {
          rarity: 5,
          version: {
            name: 'ruby',
            url: 'https://pokeapi.co/api/v2/version/7/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          },
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  sprites: {
    mDefault: 'https://pokeapi.co/media/sprites/items/master-ball.png',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  babyTriggerFor: {
    url: 'https://pokeapi.co/api/v2/evolution-chain/51/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  machines: [
    {
      machine: 'https://pokeapi.co/api/v2/machine/1/',
      versionGroup: {
        name: '1',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  cost: 34,
  flingPower: 222,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

