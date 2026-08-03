
# Berry Flavor Detail

*This model accepts additional fields of type unknown.*

## Structure

`BerryFlavorDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `berries` | [`Berry[]`](../../doc/models/berry.md) | Required, Read-only | - |
| `contestType` | [`ContestTypeSummary`](../../doc/models/contest-type-summary.md) | Required | - |
| `names` | [`BerryFlavorName[]`](../../doc/models/berry-flavor-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { BerryFlavorDetail } from 'pok-apilib';

const berryFlavorDetail: BerryFlavorDetail = {
  id: 104,
  name: 'name8',
  berries: [
    {
      potency: 10,
      berry: {
        name: 'rowap',
        url: 'https://pokeapi.co/api/v2/berry/64/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  contestType: {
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
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

