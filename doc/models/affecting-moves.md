
# Affecting Moves

*This model accepts additional fields of type unknown.*

## Structure

`AffectingMoves`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `increase` | [`Increase1[]`](../../doc/models/increase-1.md) | Required | - |
| `decrease` | [`Decrease1[]`](../../doc/models/decrease-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AffectingMoves } from 'pok-apilib';

const affectingMoves: AffectingMoves = {
  increase: [
    {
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
    }
  ],
  decrease: [
    {
      change: 5,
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
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

