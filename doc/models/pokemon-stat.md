
# Pokemon Stat

*This model accepts additional fields of type unknown.*

## Structure

`PokemonStat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `baseStat` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `effort` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `stat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonStat } from 'pok-apilib';

const pokemonStat: PokemonStat = {
  baseStat: 0,
  effort: 248,
  stat: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

