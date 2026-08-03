
# Super Contest Effect Detail

*This model accepts additional fields of type unknown.*

## Structure

`SuperContestEffectDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `appeal` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `flavorTextEntries` | [`SuperContestEffectFlavorText[]`](../../doc/models/super-contest-effect-flavor-text.md) | Required, Read-only | - |
| `moves` | [`MoveSummary[]`](../../doc/models/move-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { SuperContestEffectDetail } from 'pok-apilib';

const superContestEffectDetail: SuperContestEffectDetail = {
  id: 72,
  appeal: 176,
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
  moves: [
    {
      name: 'name4',
      url: 'url8',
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

