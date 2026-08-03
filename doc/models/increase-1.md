
# Increase 1

*This model accepts additional fields of type unknown.*

## Structure

`Increase1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `change` | `number` | Required | - |
| `move` | [`Move`](../../doc/models/move.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Increase1 } from 'pok-apilib';

const increase1: Increase1 = {
  change: -1,
  move: {
    name: 'thunder-punch',
    url: 'https://pokeapi.co/api/v2/move/9/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

