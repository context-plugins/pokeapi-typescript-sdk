
# Pokemon Specy 1

*This model accepts additional fields of type unknown.*

## Structure

`PokemonSpecy1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonSpecy1 } from 'pok-apilib';

const pokemonSpecy1: PokemonSpecy1 = {
  name: 'ivysaur',
  url: 'https://pokeapi.co/api/v2/pokemon-species/2/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

