
# Item Pocket Detail

*This model accepts additional fields of type unknown.*

## Structure

`ItemPocketDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `categories` | [`ItemCategorySummary[]`](../../doc/models/item-category-summary.md) | Required, Read-only | - |
| `names` | [`ItemPocketName[]`](../../doc/models/item-pocket-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ItemPocketDetail } from 'pok-apilib';

const itemPocketDetail: ItemPocketDetail = {
  id: 78,
  name: 'name6',
  categories: [
    {
      name: 'name8',
      url: 'url2',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  names: [
    {
      name: 'name0',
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
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

