
# Pokemon Habitat Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokemonHabitatDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `names` | [`PokemonHabitatName[]`](../../doc/models/pokemon-habitat-name.md) | Required, Read-only | - |
| `pokemonSpecies` | [`PokemonSpeciesSummary[]`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonHabitatDetail } from 'pok-apilib';

const pokemonHabitatDetail: PokemonHabitatDetail = {
  id: 100,
  name: 'name8',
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

