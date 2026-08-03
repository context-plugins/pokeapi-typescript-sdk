
# Item Category Detail

*This model accepts additional fields of type unknown.*

## Structure

`ItemCategoryDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `items` | [`ItemSummary[]`](../../doc/models/item-summary.md) | Required, Read-only | - |
| `names` | [`ItemCategoryName[]`](../../doc/models/item-category-name.md) | Required, Read-only | - |
| `pocket` | [`ItemPocketSummary`](../../doc/models/item-pocket-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ItemCategoryDetail } from 'pok-apilib';

const itemCategoryDetail: ItemCategoryDetail = {
  id: 114,
  name: 'name2',
  items: [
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
  pocket: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

