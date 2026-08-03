
# Berry Firmness Detail

*This model accepts additional fields of type unknown.*

## Structure

`BerryFirmnessDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `berries` | [`BerrySummary[]`](../../doc/models/berry-summary.md) | Required, Read-only | - |
| `names` | [`BerryFirmnessName[]`](../../doc/models/berry-firmness-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { BerryFirmnessDetail } from 'pok-apilib';

const berryFirmnessDetail: BerryFirmnessDetail = {
  id: 6,
  name: 'name4',
  berries: [
    {
      name: 'name6',
      url: 'url0',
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

