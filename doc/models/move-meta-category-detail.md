
# Move Meta Category Detail

*This model accepts additional fields of type unknown.*

## Structure

`MoveMetaCategoryDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `descriptions` | [`MoveMetaCategoryDescription[]`](../../doc/models/move-meta-category-description.md) | Required, Read-only | - |
| `moves` | [`Move[]`](../../doc/models/move.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveMetaCategoryDetail } from 'pok-apilib';

const moveMetaCategoryDetail: MoveMetaCategoryDetail = {
  id: 118,
  name: 'name6',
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
  moves: [
    {
      name: 'thunder-punch',
      url: 'https://pokeapi.co/api/v2/move/9/',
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

