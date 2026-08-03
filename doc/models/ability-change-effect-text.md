
# Ability Change Effect Text

*This model accepts additional fields of type unknown.*

## Structure

`AbilityChangeEffectText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `effect` | `string` | Required | **Constraints**: *Maximum Length*: `6000` |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AbilityChangeEffectText } from 'pok-apilib';

const abilityChangeEffectText: AbilityChangeEffectText = {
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
};
```

