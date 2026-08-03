
# Pokemon Species

*This model accepts additional fields of type unknown.*

## Structure

`PokemonSpecies`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonSpecies } from 'pok-apilib';

const pokemonSpecies: PokemonSpecies = {
  name: 'bulbasaur',
  url: 'https://pokeapi.co/api/v2/pokemon-species/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

