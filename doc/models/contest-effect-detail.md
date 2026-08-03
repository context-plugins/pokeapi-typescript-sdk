
# Contest Effect Detail

*This model accepts additional fields of type unknown.*

## Structure

`ContestEffectDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `appeal` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `jam` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `effectEntries` | [`ContestEffectEffectText[]`](../../doc/models/contest-effect-effect-text.md) | Required, Read-only | - |
| `flavorTextEntries` | [`ContestEffectFlavorText[]`](../../doc/models/contest-effect-flavor-text.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ContestEffectDetail } from 'pok-apilib';

const contestEffectDetail: ContestEffectDetail = {
  id: 164,
  appeal: 12,
  jam: 216,
  effectEntries: [
    {
      effect: 'effect8',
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
  flavorTextEntries: [
    {
      flavorText: 'flavor_text8',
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

