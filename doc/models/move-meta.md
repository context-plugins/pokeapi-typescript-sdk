
# Move Meta

*This model accepts additional fields of type unknown.*

## Structure

`MoveMeta`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ailment` | [`MoveMetaAilmentSummary`](../../doc/models/move-meta-ailment-summary.md) | Required | - |
| `category` | [`MoveMetaCategorySummary`](../../doc/models/move-meta-category-summary.md) | Required | - |
| `minHits` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `maxHits` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `minTurns` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `maxTurns` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `drain` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `healing` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `critRate` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `ailmentChance` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `flinchChance` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `statChance` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveMeta } from 'pok-apilib';

const moveMeta: MoveMeta = {
  ailment: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  category: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  minHits: 72,
  maxHits: 190,
  minTurns: 32,
  maxTurns: 224,
  drain: 60,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

