
# Pokemon Dex Entry

*This model accepts additional fields of type unknown.*

## Structure

`PokemonDexEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entryNumber` | `number` | Required | - |
| `pokedex` | [`PokedexSummary`](../../doc/models/pokedex-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonDexEntry } from 'pok-apilib';

const pokemonDexEntry: PokemonDexEntry = {
  entryNumber: 244,
  pokedex: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

