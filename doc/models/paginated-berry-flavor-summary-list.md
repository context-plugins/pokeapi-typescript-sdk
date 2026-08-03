
# Paginated Berry Flavor Summary List

*This model accepts additional fields of type unknown.*

## Structure

`PaginatedBerryFlavorSummaryList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `number` | Required | - |
| `next` | `string \| null \| undefined` | Optional | - |
| `previous` | `string \| null \| undefined` | Optional | - |
| `results` | [`BerryFlavorSummary[]`](../../doc/models/berry-flavor-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PaginatedBerryFlavorSummaryList } from 'pok-apilib';

const paginatedBerryFlavorSummaryList: PaginatedBerryFlavorSummaryList = {
  count: 123,
  results: [
    {
      name: 'name6',
      url: 'url0',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  next: 'http://api.example.org/accounts/?offset=400&limit=100',
  previous: 'http://api.example.org/accounts/?offset=200&limit=100',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

