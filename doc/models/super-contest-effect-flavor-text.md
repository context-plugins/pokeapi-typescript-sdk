
# Super Contest Effect Flavor Text

*This model accepts additional fields of type unknown.*

## Structure

`SuperContestEffectFlavorText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flavorText` | `string` | Required | **Constraints**: *Maximum Length*: `500` |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { SuperContestEffectFlavorText } from 'pok-apilib';

const superContestEffectFlavorText: SuperContestEffectFlavorText = {
  flavorText: 'flavor_text2',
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

