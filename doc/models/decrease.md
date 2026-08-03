
# Decrease

*This model accepts additional fields of type unknown.*

## Structure

`Decrease`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `maxChange` | `number` | Required | **Constraints**: `<= -1` |
| `nature` | [`Nature`](../../doc/models/nature.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Decrease } from 'pok-apilib';

const decrease: Decrease = {
  maxChange: -1,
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

