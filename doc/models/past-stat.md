
# Past Stat

*This model accepts additional fields of type unknown.*

## Structure

`PastStat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `generation` | [`Generation`](../../doc/models/generation.md) | Required | - |
| `stats` | [`Stat1[]`](../../doc/models/stat-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PastStat } from 'pok-apilib';

const pastStat: PastStat = {
  generation: {
    name: 'generation-vi',
    url: 'https://pokeapi.co/api/v2/generation/6/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  stats: [
    {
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
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

