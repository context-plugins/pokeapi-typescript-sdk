
# Pokemon Encounter 1

*This model accepts additional fields of type unknown.*

## Structure

`PokemonEncounter1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `baseScore` | `number` | Required | - |
| `pokemonSpecies` | [`PokemonSpecies`](../../doc/models/pokemon-species.md) | Required | - |
| `rate` | `number` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonEncounter1 } from 'pok-apilib';

const pokemonEncounter1: PokemonEncounter1 = {
  baseScore: 50,
  pokemonSpecies: {
    name: 'bulbasaur',
    url: 'https://pokeapi.co/api/v2/pokemon-species/1/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  rate: 30,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

