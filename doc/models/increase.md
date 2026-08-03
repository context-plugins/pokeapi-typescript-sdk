
# Increase

*This model accepts additional fields of type unknown.*

## Structure

`Increase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `maxChange` | `number` | Required | **Constraints**: `>= 1` |
| `nature` | [`Nature`](../../doc/models/nature.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Increase } from 'pok-apilib';

const increase: Increase = {
  maxChange: 2,
  nature: {
    name: 'hardy',
    url: 'https://pokeapi.co/api/v2/nature/1/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

