
# Location Detail

*This model accepts additional fields of type unknown.*

## Structure

`LocationDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `region` | [`RegionSummary`](../../doc/models/region-summary.md) | Required | - |
| `names` | [`LocationName[]`](../../doc/models/location-name.md) | Required, Read-only | - |
| `gameIndices` | [`LocationGameIndex[]`](../../doc/models/location-game-index.md) | Required, Read-only | - |
| `areas` | [`LocationAreaSummary[]`](../../doc/models/location-area-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { LocationDetail } from 'pok-apilib';

const locationDetail: LocationDetail = {
  id: 14,
  name: 'name6',
  region: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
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
  gameIndices: [
    {
      gameIndex: 32,
      generation: {
        name: 'name0',
        url: 'url4',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  areas: [
    {
      name: 'name6',
      url: 'url0',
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

