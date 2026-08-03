
# Pokemon Specy

*This model accepts additional fields of type unknown.*

## Structure

`PokemonSpecy`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Pokemon species name. |
| `url` | `string \| undefined` | Optional | The URL to get more information about the species |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonSpecy } from 'pok-apilib';

const pokemonSpecy: PokemonSpecy = {
  name: 'bulbasaur',
  url: 'https://pokeapi.co/api/v2/pokemon-species/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

