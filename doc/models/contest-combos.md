
# Contest Combos

*This model accepts additional fields of type unknown.*

## Structure

`ContestCombos`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `normal` | [`Normal`](../../doc/models/normal.md) | Required | - |
| `mSuper` | [`Super`](../../doc/models/super.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ContestCombos } from 'pok-apilib';

const contestCombos: ContestCombos = {
  normal: {
    useBefore: [
      {
        name: 'fire-punch',
        url: 'https://pokeapi.co/api/v2/move/7/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    useAfter: [
      {
        name: 'ice-punch',
        url: 'https://pokeapi.co/api/v2/move/8/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  mSuper: {
    useBefore: [
      {
        name: 'fire-punch',
        url: 'https://pokeapi.co/api/v2/move/7/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    useAfter: [
      {
        name: 'ice-punch',
        url: 'https://pokeapi.co/api/v2/move/8/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

