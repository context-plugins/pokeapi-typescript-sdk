
# Pokeathlon Stat Change

*This model accepts additional fields of type unknown.*

## Structure

`PokeathlonStatChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `maxChange` | `number` | Required | - |
| `pokeathlonStat` | [`PokeathlonStat`](../../doc/models/pokeathlon-stat.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokeathlonStatChange } from 'pok-apilib';

const pokeathlonStatChange: PokeathlonStatChange = {
  maxChange: 1,
  pokeathlonStat: {
    name: 'power',
    url: 'https://pokeapi.co/api/v2/pokeathlon-stat/2/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

