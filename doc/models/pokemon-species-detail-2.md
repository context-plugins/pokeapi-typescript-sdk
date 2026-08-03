
# Pokemon Species Detail 2

*This model accepts additional fields of type unknown.*

## Structure

`PokemonSpeciesDetail2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rate` | `number` | Required | - |
| `pokemonSpecies` | [`PokemonSpecies`](../../doc/models/pokemon-species.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonSpeciesDetail2 } from 'pok-apilib';

const pokemonSpeciesDetail2: PokemonSpeciesDetail2 = {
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
};
```

