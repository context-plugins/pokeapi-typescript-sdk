
# Pokemon Entry

*This model accepts additional fields of type unknown.*

## Structure

`PokemonEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entryNumber` | `number` | Required | - |
| `pokemonSpecies` | [`PokemonSpecies`](../../doc/models/pokemon-species.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonEntry } from 'pok-apilib';

const pokemonEntry: PokemonEntry = {
  entryNumber: 1,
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

