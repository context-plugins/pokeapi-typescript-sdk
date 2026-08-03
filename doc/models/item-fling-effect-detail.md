
# Item Fling Effect Detail

*This model accepts additional fields of type unknown.*

## Structure

`ItemFlingEffectDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `effectEntries` | [`ItemFlingEffectEffectText[]`](../../doc/models/item-fling-effect-effect-text.md) | Required, Read-only | - |
| `items` | [`ItemSummary[]`](../../doc/models/item-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ItemFlingEffectDetail } from 'pok-apilib';

const itemFlingEffectDetail: ItemFlingEffectDetail = {
  id: 18,
  name: 'name4',
  effectEntries: [
    {
      effect: 'effect8',
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  items: [
    {
      name: 'name8',
      url: 'url2',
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

