
# Gender Detail

*This model accepts additional fields of type unknown.*

## Structure

`GenderDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `pokemonSpeciesDetails` | [`PokemonSpeciesDetail2[]`](../../doc/models/pokemon-species-detail-2.md) | Required, Read-only | - |
| `requiredForEvolution` | [`RequiredForEvolution[]`](../../doc/models/required-for-evolution.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { GenderDetail } from 'pok-apilib';

const genderDetail: GenderDetail = {
  id: 214,
  name: 'name8',
  pokemonSpeciesDetails: [
    {
      rate: 1,
      pokemonSpecies: {
        name: 'bulbasaur',
        url: 'https://pokeapi.co/api/v2/pokemon-species/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  requiredForEvolution: [
    {
      name: 'wormadam',
      url: 'https://pokeapi.co/api/v2/pokemon-species/413/',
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

