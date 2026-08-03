
# Pokeathlon Stat Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokeathlonStatDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `affectingNatures` | [`AffectingNatures`](../../doc/models/affecting-natures.md) | Required, Read-only | - |
| `names` | [`PokeathlonStatName[]`](../../doc/models/pokeathlon-stat-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokeathlonStatDetail } from 'pok-apilib';

const pokeathlonStatDetail: PokeathlonStatDetail = {
  id: 76,
  name: 'name4',
  affectingNatures: {
    decrease: [
      {
        maxChange: -1,
        nature: {
          name: 'hardy',
          url: 'https://pokeapi.co/api/v2/nature/1/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        },
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    increase: [
      {
        maxChange: 2,
        nature: {
          name: 'hardy',
          url: 'https://pokeapi.co/api/v2/nature/1/',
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
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

