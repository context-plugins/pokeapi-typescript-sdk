
# Stat Change

*This model accepts additional fields of type unknown.*

## Structure

`StatChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `change` | `number` | Required | - |
| `stat` | [`Stat`](../../doc/models/stat.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { StatChange } from 'pok-apilib';

const statChange: StatChange = {
  change: 2,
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

