
# Characteristic Detail

*This model accepts additional fields of type unknown.*

## Structure

`CharacteristicDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `geneModulo` | `number` | Required | - |
| `possibleValues` | `number[]` | Required, Read-only | - |
| `highestStat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - |
| `descriptions` | [`CharacteristicDescription[]`](../../doc/models/characteristic-description.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { CharacteristicDetail } from 'pok-apilib';

const characteristicDetail: CharacteristicDetail = {
  id: 248,
  geneModulo: 92,
  possibleValues: [
    0,
    5,
    10,
    15,
    20,
    25,
    30
  ],
  highestStat: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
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
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

