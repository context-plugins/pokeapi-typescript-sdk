
# Contest Effect Effect Text

*This model accepts additional fields of type unknown.*

## Structure

`ContestEffectEffectText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `effect` | `string` | Required | **Constraints**: *Maximum Length*: `6000` |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ContestEffectEffectText } from 'pok-apilib';

const contestEffectEffectText: ContestEffectEffectText = {
  effect: 'effect0',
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
};
```

