
# Berry Detail

*This model accepts additional fields of type unknown.*

## Structure

`BerryDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `growthTime` | `number \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `maxHarvest` | `number \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `naturalGiftPower` | `number \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `size` | `number \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `smoothness` | `number \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `soilDryness` | `number \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `firmness` | [`BerryFirmnessSummary`](../../doc/models/berry-firmness-summary.md) | Required | - |
| `flavors` | [`Flavor[]`](../../doc/models/flavor.md) | Required, Read-only | - |
| `item` | [`ItemSummary`](../../doc/models/item-summary.md) | Required | - |
| `naturalGiftType` | [`TypeSummary`](../../doc/models/type-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { BerryDetail } from 'pok-apilib';

const berryDetail: BerryDetail = {
  id: 214,
  name: 'name2',
  firmness: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  flavors: [
    {
      potency: 10,
      flavor: {
        name: 'spicy',
        url: 'https://pokeapi.co/api/v2/berry-flavor/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  item: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  naturalGiftType: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  growthTime: 216,
  maxHarvest: 108,
  naturalGiftPower: 234,
  size: 84,
  smoothness: 46,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

