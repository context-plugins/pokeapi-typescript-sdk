
# Type Game Index

*This model accepts additional fields of type unknown.*

## Structure

`TypeGameIndex`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `gameIndex` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { TypeGameIndex } from 'pok-apilib';

const typeGameIndex: TypeGameIndex = {
  gameIndex: 180,
  generation: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

