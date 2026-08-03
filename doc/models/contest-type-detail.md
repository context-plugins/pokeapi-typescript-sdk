
# Contest Type Detail

*This model accepts additional fields of type unknown.*

## Structure

`ContestTypeDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `berryFlavor` | [`BerryFlavorSummary`](../../doc/models/berry-flavor-summary.md) | Required, Read-only | - |
| `names` | [`ContestTypeName[]`](../../doc/models/contest-type-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ContestTypeDetail } from 'pok-apilib';

const contestTypeDetail: ContestTypeDetail = {
  id: 24,
  name: 'name6',
  berryFlavor: {
    name: 'name8',
    url: 'url2',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  names: [
    {
      name: 'name0',
      color: 'color4',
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

