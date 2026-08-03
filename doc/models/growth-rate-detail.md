
# Growth Rate Detail

*This model accepts additional fields of type unknown.*

## Structure

`GrowthRateDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `formula` | `string` | Required | **Constraints**: *Maximum Length*: `500` |
| `descriptions` | [`GrowthRateDescription[]`](../../doc/models/growth-rate-description.md) | Required, Read-only | - |
| `levels` | [`Experience[]`](../../doc/models/experience.md) | Required, Read-only | - |
| `pokemonSpecies` | [`PokemonSpeciesSummary[]`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { GrowthRateDetail } from 'pok-apilib';

const growthRateDetail: GrowthRateDetail = {
  id: 0,
  name: 'name0',
  formula: 'formula6',
  descriptions: [
    {
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      description: 'description8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  levels: [
    {
      level: 152,
      experience: 178,
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  pokemonSpecies: [
    {
      name: 'name4',
      url: 'url8',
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

