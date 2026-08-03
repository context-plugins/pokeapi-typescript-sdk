
# Pokemon Shape Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokemonShapeDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `awesomeNames` | [`AwesomeName[]`](../../doc/models/awesome-name.md) | Required, Read-only | - |
| `names` | [`Name1[]`](../../doc/models/name-1.md) | Required, Read-only | - |
| `pokemonSpecies` | [`PokemonSpeciesSummary[]`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonShapeDetail } from 'pok-apilib';

const pokemonShapeDetail: PokemonShapeDetail = {
  id: 128,
  name: 'name0',
  awesomeNames: [
    {
      awesomeName: 'Pomaceous',
      language: {
        name: 'en',
        url: 'https://pokeapi.co/api/v2/language/9/',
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
      url: 'https://pokeapi.co/api/v2/language/9/',
      name: 'Ball',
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

