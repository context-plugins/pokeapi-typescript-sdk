
# Held Item 1

*This model accepts additional fields of type unknown.*

## Structure

`HeldItem1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `item` | [`Item`](../../doc/models/item.md) | Required | - |
| `versionDetails` | [`VersionDetail3[]`](../../doc/models/version-detail-3.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { HeldItem1 } from 'pok-apilib';

const heldItem1: HeldItem1 = {
  item: {
    name: '1',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionDetails: [
    {
      rarity: 5,
      version: {
        name: 'ruby',
        url: 'https://pokeapi.co/api/v2/version/7/',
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

