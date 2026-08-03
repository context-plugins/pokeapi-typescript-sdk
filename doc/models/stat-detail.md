
# Stat Detail

*This model accepts additional fields of type unknown.*

## Structure

`StatDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `gameIndex` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `isBattleOnly` | `boolean \| undefined` | Optional | - |
| `affectingMoves` | [`AffectingMoves`](../../doc/models/affecting-moves.md) | Required, Read-only | - |
| `affectingNatures` | [`AffectingNatures1`](../../doc/models/affecting-natures-1.md) | Required, Read-only | - |
| `affectingItems` | [`AffectingItem[]`](../../doc/models/affecting-item.md) | Required, Read-only | - |
| `characteristics` | [`CharacteristicSummary[]`](../../doc/models/characteristic-summary.md) | Required, Read-only | - |
| `moveDamageClass` | [`MoveDamageClassSummary`](../../doc/models/move-damage-class-summary.md) | Required | - |
| `names` | [`StatName[]`](../../doc/models/stat-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { StatDetail } from 'pok-apilib';

const statDetail: StatDetail = {
  id: 186,
  name: 'name6',
  gameIndex: 116,
  affectingMoves: {
    increase: [
      {
        change: -1,
        move: {
          name: 'thunder-punch',
          url: 'https://pokeapi.co/api/v2/move/9/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        },
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    decrease: [
      {
        change: 5,
        move: {
          name: 'thunder-punch',
          url: 'https://pokeapi.co/api/v2/move/9/',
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
  },
  affectingNatures: {
    increase: [
      {
        name: 'lonely',
        url: 'https://pokeapi.co/api/v2/nature/6/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    decrease: [
      {
        name: 'bold',
        url: 'https://pokeapi.co/api/v2/nature/2/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  affectingItems: [
    {
      name: 'protein',
      url: 'https://pokeapi.co/api/v2/item/46/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  characteristics: [
    {
      url: 'url8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  moveDamageClass: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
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
  isBattleOnly: false,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

