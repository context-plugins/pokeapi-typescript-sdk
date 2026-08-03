
# Pokemon Color Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokemonColorDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `names` | [`PokemonColorName[]`](../../doc/models/pokemon-color-name.md) | Required, Read-only | - |
| `pokemonSpecies` | [`PokemonSpeciesSummary[]`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonColorDetail } from 'pok-apilib';

const pokemonColorDetail: PokemonColorDetail = {
  id: 124,
  name: 'name4',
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

