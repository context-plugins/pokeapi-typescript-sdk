
# Paginated Location Area Summary List

*This model accepts additional fields of type unknown.*

## Structure

`PaginatedLocationAreaSummaryList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `number` | Required | - |
| `next` | `string \| null \| undefined` | Optional | - |
| `previous` | `string \| null \| undefined` | Optional | - |
| `results` | [`LocationAreaSummary[]`](../../doc/models/location-area-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PaginatedLocationAreaSummaryList } from 'pok-apilib';

const paginatedLocationAreaSummaryList: PaginatedLocationAreaSummaryList = {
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

