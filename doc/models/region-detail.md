
# Region Detail

*This model accepts additional fields of type unknown.*

## Structure

`RegionDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `locations` | [`LocationSummary[]`](../../doc/models/location-summary.md) | Required, Read-only | - |
| `mainGeneration` | [`GenerationSummary \| null`](../../doc/models/generation-summary.md) | Required, Read-only | - |
| `names` | [`RegionName[]`](../../doc/models/region-name.md) | Required, Read-only | - |
| `pokedexes` | [`PokedexSummary[]`](../../doc/models/pokedex-summary.md) | Required, Read-only | - |
| `versionGroups` | [`VersionGroup[]`](../../doc/models/version-group.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { RegionDetail } from 'pok-apilib';

const regionDetail: RegionDetail = {
  id: 178,
  name: 'name6',
  locations: [
    {
      name: 'name8',
      url: 'url2',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  mainGeneration: {
    name: 'name4',
    url: 'url8',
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
  pokedexes: [
    {
      name: 'name4',
      url: 'url8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  versionGroups: [
    {
      name: '1',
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

