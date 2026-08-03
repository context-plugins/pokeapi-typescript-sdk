
# Item Attribute Detail

*This model accepts additional fields of type unknown.*

## Structure

`ItemAttributeDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `descriptions` | [`ItemAttributeDescription[]`](../../doc/models/item-attribute-description.md) | Required, Read-only | - |
| `items` | [`Item[]`](../../doc/models/item.md) | Required, Read-only | - |
| `names` | [`ItemAttributeName[]`](../../doc/models/item-attribute-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ItemAttributeDetail } from 'pok-apilib';

const itemAttributeDetail: ItemAttributeDetail = {
  id: 142,
  name: 'name2',
  descriptions: [
    {
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      description: 'description8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  items: [
    {
      name: '1',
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

