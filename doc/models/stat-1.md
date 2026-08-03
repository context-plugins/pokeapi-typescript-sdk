
# Stat 1

*This model accepts additional fields of type unknown.*

## Structure

`Stat1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `baseStat` | `number` | Required | - |
| `effort` | `number` | Required | - |
| `stat` | [`Stat`](../../doc/models/stat.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Stat1 } from 'pok-apilib';

const stat1: Stat1 = {
  baseStat: 45,
  effort: 0,
  stat: {
    name: 'attack',
    url: 'https://pokeapi.co/api/v2/stat/1/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

