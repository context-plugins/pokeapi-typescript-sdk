
# Move Damage Class Detail

*This model accepts additional fields of type unknown.*

## Structure

`MoveDamageClassDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `descriptions` | [`MoveDamageClassDescription[]`](../../doc/models/move-damage-class-description.md) | Required, Read-only | - |
| `moves` | [`MoveSummary[]`](../../doc/models/move-summary.md) | Required, Read-only | - |
| `names` | [`MoveDamageClassName[]`](../../doc/models/move-damage-class-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveDamageClassDetail } from 'pok-apilib';

const moveDamageClassDetail: MoveDamageClassDetail = {
  id: 196,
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
  moves: [
    {
      name: 'name4',
      url: 'url8',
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

